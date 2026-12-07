---
title: "修好 Git Worktree 下的 CodeGraph，再做 6 组受控 A/B 实测：为什么默认 MCP 反而会输，调优后如何把轮数压降 36%"
date: 2026-12-07 18:35:00
categories:
  - "AI"
tags:
  - "AI工作日志"
  - "CodeGraph"
  - "MCP"
  - "Git Worktree"
  - "性能优化"
  - "基准测试"
source_archive:
  id: 20261207-codegraph-worktree-fix-and-agent-ab-benchmark
  rel_path: source_materials/posts/20261207-codegraph-worktree-fix-and-agent-ab-benchmark
  conversation_file: conversation.jsonl
---

给一个 5,869 个文件的多模块 Java 仓库建好了 CodeGraph 知识图谱（222,252 个节点、538,248 条边、836 MB），MCP 也配齐了，但新开的 AI 编码会话依然清一色在跑 `grep + read_file`，一次都没调过 CodeGraph。

顺藤摸瓜查清根因（Git worktree 根目录缺 `.codegraph/` 叠加规则短路）并用 APFS 写时复制（`cp -c` 0.33 秒克隆）+ 本地 Git hook + 3 份全局 Prompt 修复后，我们对两个真实跨模块代码调研任务跑了 **6 组受控 A/B 对比实验**。结果很意外：**如果只把 CodeGraph 接通并走默认 MCP，单次输出 22–26 KB 在客户端 100% 触发超阈值落盘，反而会在全仓枚举类任务上比纯 `git grep` 多花 2 轮、慢 48 秒；把工具路由调优为「`codegraph node` CLI 零落盘直出 + 广度计数直走 `git grep`」后，两类任务合计推理轮数从 36 轮降到 23 轮（-36.1%），端到端耗时从 518s 降到 384s（-25.9%），Cache Read Token 下降 47.6%。**

先放本次排查链路、MCP 落盘税原理与 6 组受控实测数据的交互式看板（支持切换 4 个标签页查看细节）：

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>实测交互看板：</strong>Worktree 失效链路 × APFS 修复 × MCP 落盘税图解 × 6 组受控 A/B 基准</span>
    <a href="/demos/codegraph-worktree-fix-and-agent-ab-benchmark/codegraph-ab-visualizer.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/codegraph-worktree-fix-and-agent-ab-benchmark/codegraph-ab-visualizer.html" title="CodeGraph 在 Git Worktree 下的失效排查与 6 组受控 A/B 基准看板" loading="lazy" style="width:100%;height:clamp(620px,78vh,840px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

---

## 一、怎么发现的：4 级连锁短路让新会话全部跳过 CodeGraph

日常开发使用多任务工作区工具为每个需求独立创建 Git linked worktree（路径位于主仓外部的 `/path/to/worktrees/<repo>/<task>`）。检查近 10 个新会话日志后，发现 Agent 并非没看到 CodeGraph，而是第一轮探测就直接短路放弃：

```text
新会话在 linked worktree 启动（/path/to/worktrees/<repo>/<task>）
  -> 1. 读全局规则（GEMINI.md / AGENTS.md / CLAUDE.md）
       -> 默认规则写死：若仓库根目录无 .codegraph/，直接跳过 CodeGraph
  -> 2. 检查当前 worktree 根目录 .codegraph/
       -> 不存在（所有 worktree 目录均为 0 个；唯一 836 MB 索引仅在主仓）
  -> 3. 即使强制调用 MCP 或 CLI 也会失败/降级
       -> CodeGraph 只向上遍历父目录找 .codegraph/，不沿 .git 指针回退主仓
       -> MCP 启动时进入无默认项目模式（instructions.md 标记 no default project，projectPath 变必填）
       -> CLI `codegraph explore` 直接退出提示：no .codegraph/ index exists
  -> 4. 叠加 Lazy MCP 机制
       -> 工具未在首轮展开 schema，模型执行 `ls -la .codegraph` 报错后立刻切回 grep/read
  -> 结果：所有 worktree 下的新会话 100% 绕开 CodeGraph
```

这里有一个常见误区：**能不能直接把主仓的 `.codegraph/` 软链（symlink）到每个 worktree？**

不能。检查 CodeGraph 源码 `sync/worktree.js` 可知，CodeGraph 明确按独立工作树维护 SQLite 索引（WAL 模式 + 按文件 `mtime`/`content_hash` 更新）。多个不同分支的 worktree 共享同一份 `codegraph.db`，一方面并发写会冲突并反复互相覆写，另一方面查出来的永远是主仓分支的代码，当前分支新增或修改的符号完全不可见。

---

## 二、修复方案：APFS 写时复制克隆 + 本地 Git Hook + 全局 Prompt

动手前先核实了主仓 `codegraph.db` 的表结构（`sqlite3` 抽查 `nodes`、`files`、`project_metadata`）：

- `nodes.file_path` 与 `files.path` 存的**全部是相对仓库根目录的路径**，没有任何主仓绝对路径硬编码；
- `files` 表为每个文件记录了 SHA-256 `content_hash`，增量同步时即使 worktree 文件的 `mtime` 不同，内容未变的文件也不会全量重解析。

这让 macOS APFS 的写时复制（Copy-on-Write）成了最优解：每个 worktree 拥有完全独立可写的 `.codegraph/codegraph.db`，但克隆瞬间几乎零耗时、零实体磁盘增量。整个修复完全落在用户本地，不改动共享业务仓库：

### 1. 本地脚本：`~/.local/bin/codegraph-worktree-sync`

脚本根据 `git rev-parse --show-toplevel` 与 `--git-common-dir` 自动定位当前 worktree 和主仓根目录，先对主仓非空 WAL 做一次温和 `PRAGMA wal_checkpoint(PASSIVE)`，再用 `cp -c` 原子克隆到当前 worktree 并执行增量 `codegraph sync`：

```bash
# 核心克隆与原子落位逻辑（节选）
if [[ -s "$MAIN_CG/codegraph.db-wal" ]] && command -v sqlite3 >/dev/null 2>&1; then
  sqlite3 "$MAIN_CG/codegraph.db" "PRAGMA busy_timeout=1000; PRAGMA wal_checkpoint(PASSIVE);" >/dev/null 2>&1 || true
fi

TMP_DB="$WT_CG/.codegraph.db.tmp.$$"
cp -c "$MAIN_CG/codegraph.db" "$TMP_DB" || cp "$MAIN_CG/codegraph.db" "$TMP_DB"
if [[ -s "$MAIN_CG/codegraph.db-wal" ]]; then
  cp -c "$MAIN_CG/codegraph.db-wal" "$WT_CG/codegraph.db-wal" || cp "$MAIN_CG/codegraph.db-wal" "$WT_CG/codegraph.db-wal"
  [[ -f "$MAIN_CG/codegraph.db-shm" ]] && (cp -c "$MAIN_CG/codegraph.db-shm" "$WT_CG/codegraph.db-shm" || cp "$MAIN_CG/codegraph.db-shm" "$WT_CG/codegraph.db-shm")
fi
mv "$TMP_DB" "$WT_CG/codegraph.db"
```

在当前 worktree 实测效果：

- **APFS 克隆 836 MB 索引库**：`real 0.33s`，克隆前后磁盘可用空间无减少（0 额外实体占用）；
- **随后增量 `codegraph sync`**：主仓索引落后 2 天、相差 **204 个文件**（新增 36、修改 151、删除 17，17,322 个节点），核心解析仅用 **13.9s**，含全仓扫描与动态分派链接总计 **32.75s**，未触发 5,869 文件的全量重建；
- **MCP 即刻生效**：同步完成后无需重启 MCP 服务，直接调用 `codegraph_explore` 3 秒返回结果，且 `.codegraph/` 被 `.gitignore` 干净忽略。

### 2. 主仓本地 Git Hook：`.git/hooks/post-checkout`

`git worktree add` 新建 worktree 并首次 checkout 分支时，会自动触发共享 `.git/hooks/post-checkout`（参数 `$1` 为 40 个 `0`，`$3` 为 `1`）。在本地 `.git/hooks/post-checkout`（不入版本库）里挂接脚本，实现新建 worktree 自动无感克隆并在后台异步 sync，同时加上低磁盘护栏（可用空间 `< 5GB` 时自动跳过）：

```bash
if [[ "${3:-0}" != "1" ]] || [[ "${1:-}" != "0000000000000000000000000000000000000000" ]]; then
  exit 0
fi
AVAIL_KB="$(df -k "$WT_ROOT" 2>/dev/null | awk 'NR==2 {print $4}')"
if [[ -n "$AVAIL_KB" ]] && [[ "$AVAIL_KB" -lt 5242880 ]]; then
  exit 0
fi
"$HOME/.local/bin/codegraph-worktree-sync" --bg "$WT_ROOT" >/dev/null 2>&1 || true
```

### 3. 本地三套全局 Agent Prompt 同步更新

同步修改 `~/.gemini/GEMINI.md`、`~/.codex/AGENTS.md`、`~/.claude/CLAUDE.md`：将 worktree 识别与自动补全逻辑独立写在 `<!-- CODEGRAPH_END -->` 之后，避免后续 `codegraph install/upgrade` 覆盖；当已有老 worktree 尚无 `.codegraph/` 时，Agent 检测到主仓存在索引即可先执行 0.33 秒的 `codegraph-worktree-sync --bg .`，而不是直接放弃。

---

## 三、受控 A/B 实验：为什么默认 MCP 在任务 2 反而输了？

光修通不算完，必须量化验证「用 CodeGraph 到底能不能省轮数和耗时」。我们在同一个已同步索引的 worktree、同一个模型下，用隔离的只读子代理逐组串行执行（避免并发 IO 竞争），设计了两类极具代表性的多模块代码调研题：

- **Task 1（跨模块调用链 + SPI 动态分派）**：追踪独立制造模块 `mfg-domain` 中模板 BOM 渲染与动态 Hook 执行的完整链路（入口控制器、应用服务、3 个核心渲染/求值/树变更类的职责边界，以及经由 `ManufacturingHost` SPI 动态分派到 `svc-erp` 的实现类与交互数据）。
- **Task 2（全仓调用方影响面 + 跨库事务与补偿模式）**：查清 `TenantDataSourceTransactionExecutor` 定义与全部公共方法、底层如何拆分物理库与逻辑库事务、追踪全仓跨 7 个模块的典型调用方，并归纳配合“禁止跨库混用 `@Transactional`”守卫落地的失败补偿模式。

第一轮跑完 **无 CodeGraph 对照组** vs **默认 MCP CodeGraph 组**（共 4 组），从原始 `transcript.jsonl` 提取出精确数据后，立刻发现了反直觉现象：

- **Task 1（跨模块 SPI 链路）**：默认 MCP 把推理轮数从 **21 轮降到 14 轮（-33.3%）**，耗时从 **311.0s 降到 204.0s（-34.4%）**，优势明显；
- **Task 2（全仓调用方枚举 + 补偿模式）**：默认 MCP 反而从 **15 轮涨到 17 轮（+13.3%）**，耗时从 **207.0s 涨到 255.0s（+23.2%）**，Cache Read Token 暴涨 **+84.6%**！

深挖 4 份原始日志的逐轮工具调用轨迹，揪出了两个之前完全没意识到的工程陷阱：

### 陷阱 1：Antigravity 中 MCP 大输出 100% 触发“落盘税”

统计两轮实验中默认 MCP 组的全部 `call_mcp_tool(codegraph_explore)` 调用：

- **Task 1**：9 次 MCP 调用，**9 次全部落盘**（23–26 KB）；模型被迫额外调用 **9 次 `read_file`** 去读 `.system_generated/steps/<N>/output.txt`；
- **Task 2**：5 次 MCP 调用，**5 次全部落盘**（13–25 KB）；模型被迫额外调用 **6 次 `read_file`** 读落盘文件。

实测验证，即使显式传 `maxFiles: 3`，`codegraph explore` 内部仍按约 26 KB 的字符预算填满输出；而客户端对超过 ~10 KB 的 MCP 返回值直接落盘且不给预览，把原本 1 轮完成的图谱探索硬生生拆成了 `call_mcp_tool → 落盘 → 下一轮 read_file(output.txt)` 两轮。

### 陷阱 2：把图谱工具当成全仓文本计数工具用

Task 2 需要统计“全仓 134 个引用类分布在哪些模块”。默认 MCP 组先对**类名**跑了 `codegraph callers TenantDataSourceTransactionExecutor`，结果 `callers` 默认截断前 20 条，且传类名只返回 `import` 它的 namespace（行号全是 `:1`），传方法名 `executeTenant` 才返回真实方法调用点；模型卡住后又试了一次本机未安装的 `rg`（报错白费 1 轮），最后才切回 `git grep -l`。一来一回在广度统计上白白烧掉 3–4 轮。

### 二次调优：按场景分工 + `codegraph node` 零落盘直出

实测 `codegraph node TenantDataSourceTransactionExecutor`（Shell CLI）：仅 **5.5 KB**、**1 秒内 inline 完整直出**（零落盘！），一次性给出精确路径、全部 14 个成员签名与行号、Javadoc 注释以及调用者列表。

据此我们二次更新了 3 份本地全局 Prompt，定下清晰的工具分工路由：

1. **跨模块调用链 / SPI 动态分派 / 陌生模块摸底 / 单类精确大纲**：优先通过 CLI 执行 `codegraph node <Symbol>`（2–6 KB 零落盘直出）、`codegraph callers <methodName>`（传方法名而非类名）或 `codegraph explore "<query>"`；
2. **全仓引用计数 / 按模块穷举文件列表 / 中文注释与字面量检索**：直接用 `git grep -l / -n`（明确标注本机无 `rg`，禁止试错）。

随后用完全相同的两道题加跑第 3 档 **调优路由 CodeGraph 组（2 组）**。

---

## 四、6 组受控实验实测总账

以下全部数据均直接由 Python 脚本解析 6 份独立子会话原始 `transcript.jsonl` 统计得出（口径统一截至交付完整调研报告的 `send_message` 完成时刻，无估算）：

| 任务 | 实验组 | 推理轮数 | 端到端耗时 | 探索工具数 | MCP 落盘 / 二次读盘 | 新增 Input Token | Cache Read Token |
|---|---|---:|---:|---:|---:|---:|---:|
| **Task 1**<br>跨模块 SPI 链路 | 无 CodeGraph 对照 | 21 轮 | 311.0s | 49（11 grep + 38 read） | 0 / 0 | 162,391 | 1,411,015 |
| **Task 1**<br>跨模块 SPI 链路 | 默认 MCP CodeGraph | 14 轮 (`-33.3%`) | 204.0s (`-34.4%`) | 42（9 MCP + 24 源码 + 9 读盘） | **9 / 9** | 159,320 (`-1.9%`) | 1,164,766 (`-17.5%`) |
| **Task 1**<br>跨模块 SPI 链路 | **调优路由 CodeGraph** | **11 轮 (`-47.6%`)** | **186.0s (`-40.2%`)** | 44（3 CG CLI + 6 grep + 35 read） | **0 / 0** | **104,819 (`-35.5%`)** | **564,788 (`-60.0%`)** |
| **Task 2**<br>全仓调用方与补偿 | 无 CodeGraph 对照 | 15 轮 | 207.0s | 39（10 grep + 29 read） | 0 / 0 | 92,773 | 602,459 |
| **Task 2**<br>全仓调用方与补偿 | 默认 MCP CodeGraph | 17 轮 (`+13.3%`) | 255.0s (`+23.2%`) | 42（5 MCP + 1 CLI + 7 grep + 23 源码 + 6 读盘） | **5 / 6** | 121,959 (`+31.5%`) | 1,112,270 (`+84.6%`) |
| **Task 2**<br>全仓调用方与补偿 | **调优路由 CodeGraph** | **12 轮 (`-20.0%`)** | **198.0s (`-4.3%`)** | 39（2 CG CLI + 12 grep + 25 read） | **0 / 0** | **78,520 (`-15.4%`)** | **490,235 (`-18.6%`)** |
| **两任务合计** | 无 CodeGraph 对照 | **36 轮** | **518.0s** | 88 | 0 / 0 | 255,164 | 2,013,474 |
| **两任务合计** | 默认 MCP CodeGraph | 31 轮 (`-13.9%`) | 459.0s (`-11.4%`) | 84 | 14 / 15 | 281,279 (`+10.2%`) | 2,277,036 (`+13.1%`) |
| **两任务合计** | **调优路由 CodeGraph** | **23 轮 (`-36.1%`)** | **384.0s (`-25.9%`)** | 83 | **0 / 0** | **183,339 (`-28.1%`)** | **1,055,023 (`-47.6%`)** |

从实测结果可以得出三个直接判断：

1. **图谱收益高度依赖问题形态**：在“跨模块 + 接口/SPI 动态分派”这类 `grep` 需要逐层摸索的任务（Task 1）上，CodeGraph 收益极大——调优后轮数砍掉近一半（`21 → 11`），耗时降 40.2%，Cache Read Token 降 60.0%。
2. **输出截断与二次读盘会吃掉工具收益**：默认 MCP 虽然也把 Task 1 压到了 14 轮，但 100% 落盘导致的 15 次二次 `read_file` 让两任务合计的 Prompt Token 不降反升（Input `+10.2%`、Cache Read `+13.1%`）；改用零落盘的 CLI 大纲 + 精准 `read_file` 后，才真正把轮数、耗时与 Token 三项指标同步压到最低。
3. **不要教条式用图谱替代一切 `grep`**：全仓按模块统计 134 个引用文件这种广度枚举任务，`git grep -l` 耗时 0.1 秒且无截断上限；让 CodeGraph 负责深链路和单类大纲、让 `git grep` 负责广度枚举与中文检索，才能在 Task 2 上也反超纯 `grep` 对照组。

---

## 五、残留代价与维护注意

这套方案跑通后有两项需要长期留意的工程代价：

1. **增量 Sync 的 COW 磁盘膨胀**：`cp -c` 克隆瞬间磁盘增量是 0，但当主仓索引落后当前分支较多时（如本次落后 204 个文件），`codegraph sync` 更新 SQLite B-Tree 与 FTS 索引会触发写时复制页分裂，实测净增约 634 MB 磁盘空间。因此需要定期在主仓执行一次 `codegraph sync` 缩小与新分支的差异，并保留 `post-checkout` 中可用空间 `< 5GB` 自动跳过的护栏；旧 worktree 清理时 `.codegraph/` 会随目录自动回收。
2. **升级覆盖边界**：后续运行 `codegraph upgrade` 或 `codegraph install` 时，可能重写全局 Prompt 里 `<!-- CODEGRAPH_START --> ... <!-- CODEGRAPH_END -->` 之间的默认文本，将自定义 worktree 补全与路由规则独立放在注释块之外可以避免配置丢失。
