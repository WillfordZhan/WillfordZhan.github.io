---
title: "从 546 次 AI 编码会话日志抠出 10 倍提速：本地增量编译、SSH 并发复用与事件驱动发布实录"
date: 2026-12-07 17:35:00
categories:
  - "AI"
tags:
  - "AI工作日志"
  - "性能优化"
  - "Maven"
  - "SSH"
  - "CI/CD"
  - "工程效能"
source_archive:
  id: 20261207-dev-deploy-loop-10x-optimization
  rel_path: source_materials/posts/20261207-dev-deploy-loop-10x-optimization
  conversation_file: conversation.jsonl
---

上一篇把多模块 Java 仓库的 CI 构建从 **216 秒压到 29 秒** 之后，实际跑完一轮「改代码 → 本地单测 → 推送等 CI → 部署容器 → 等启动 → 切流」体感上依然要 **8–11 分钟**。CI 不再是唯一瓶颈，真正的时间被分散吃掉在本地编译、SSH 握手、重复巡检和粗粒度盲等里。

为了不靠拍脑袋优化，我们直接拉取了近 21 天的 **546 个 AI 编码会话日志**（75 个 Antigravity + 471 个 Codex），按命令类型统计真实耗时，抓出累计 **30,948 秒（约 8.6 小时）** 的五大纯等待黑洞。逐项落地改造并做真机实测后，**本地增量编译从 63–114s 降到 1.72s，生产组快照从 7.88s 降到 0.38s，单次 SSH 从 1.12s 降到 0.098s，部署后等待从 150s 固定盲等改为就绪 2 秒内返回**。

先放本次全链路审计、四大核心原理与实测结果的交互可视化看板（支持切换 4 个标签页，点击耗时条与状态机节点查看细节）：

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>实战可视化看板：</strong>546 会话耗时审计 × 4 大优化原理图解 × 前后实测对比 × 真机排坑</span>
    <a href="/demos/dev-deploy-loop-10x-optimization/dev-deploy-visualizer.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/dev-deploy-loop-10x-optimization/dev-deploy-visualizer.html" title="从 546 次 AI 编码会话日志抠出 10 倍提速全链路可视化" loading="lazy" style="width:100%;height:clamp(620px,78vh,840px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

---

## 一、怎么发现的：对 546 个会话日志做耗时审计

靠日常体感只能记住“某次 CI 很慢”或“某个服务启动慢”，真正高频的小耗时只有拉全量调用记录才能显形。统计近 21 天 546 个会话的终端工具执行时长，整条研发发布链路的等待结构立刻露了出来：

```text
开发与发布全链路（优化前单轮 ~8–11 分钟，21 天累计等待 30,948s）
  ├── 1. 本地编译 / 单测 (mvn -pl ... -am test) ...... 9,024s / 144 次（均值 63s，P90 114s）
  │      └── 141/143 次跑冷启动单线程 mvn；2 个死文件致 3,486 类每次全量重编
  ├── 2. 推送与等 CI / 前端流水线 .................... 8,469s /  41 次（历史均值 207s）
  │      └── CI 本体已压到 29s，但轮询仍 10–20s 一查、前端文档要求盲睡 120s
  ├── 3. 部署后定时盲等服务启动 (schedule 150s) ...... 5,470s /  55 次（均值 100s）
  │      └── 服务本体启动慢（已另开专项）+ 无事件驱动探测，只能定长硬等
  ├── 4. 常规 git / ssh 交互 ......................... 4,315s / 669 次（单次握手 ~0.9–1.5s）
  │      └── 入口网关、应用节点、构建机、Git 托管每次重走完整 SSH 握手
  └── 5. 部署 / 快照 / 切流 / 停备机脚本 ............. 3,670s / 131 次（单次串行 4–16 条 SSH）
         └── 生产组快照串行发 7 条 SSH，重复读 docker ps / .env 2 遍、入口 Nginx 3 遍
```

拆完账发现一个共性：**真正执行业务动作往往只需几秒，约 90% 的时间都在「重复全量编译 3,500 个类」「重复 SSH 握手并连查三遍同一份 Nginx 配置」「按 15–160 秒粗粒度盲等」里空耗。**

---

## 二、四个核心优化点的原理与落法

### 1. 本地编译：删 2 个死文件 + 安装 `mvnd 1.0.6`（`63–114s → 1.72s`）

**原流程为什么慢**：在上一篇 CI 排查时，已经定位到主业务模块 `biz-core`（3,036 个类）和核心服务模块 `svc-erp`（450 个类）各有一个不产出 `.class` 的死 `.java` 文件（一个 0 字节空 VO `DeadQueryVo.java`，一个 369 行全注释 Controller `CommentedPluginController.java`）。`maven-compiler-plugin` 做增量判定时会比对 `src/main/java/*.java` 与 `target/classes/*.class`；只要存在不产出字节码的源文件，整个模块就会被永久判为 `Changes detected - recompiling the module!`，叠加 12 核开发机每次冷启动单线程 `mvn`，改一行测试也要硬等一分多钟。

**改法与取舍**：
- 业务仓库直接 `git rm` 删掉上述 2 个无引用死文件；
- 本机安装官方 Apache `mvnd 1.0.6`（内置 Maven `3.9.16`，原生支持 JDK 11，避开需要 JDK 17 + Maven 4 的 `2.x`），通过包装脚本固定 `MVND_HOME` 与 `JAVA_HOME`，确保任何子 Shell 与 IDE 终端都能直接复用常驻 JVM 守护进程。

实测验证：首次全量编译 `biz-core` + `svc-erp` 耗时 `62.5s`；二次运行 `mvnd -pl svc-erp -am test-compile -Dmaven.gitcommitid.skip=true`，全部 12 个模块命中 `Nothing to compile - all classes are up to date`，总耗时 **`1.72s`**（Maven Wall Clock **`1.293s`**）。

### 2. SSH 复用 + 快照脚本合并并发（`7.88s → 0.38s`）

**原流程为什么慢**：
- 本机 `~/.ssh/config` 未对高频云端节点与私有 Git 托管开启连接复用，每条短命令和每次 `git push/fetch` 都要重新建立 TCP 与 SSH 握手（实测 `1.12s`）；
- 双活服务组快照 `snapshot_group` 原本按实例循环串行发 SSH：2 个实例各自查一遍 `docker ps`、读一遍 `.env`、读一遍入口 Nginx，外层组快照又读第 3 遍 Nginx，共 **7 条串行 SSH**（实测 `7.88s`）；`deploy-service.py dry-run` 规划完目标实例后，`before` 快照又重查一次入口 Nginx，共 **4 条串行 SSH**（实测 `4.83s`）。

**改法与边界**：
- 在 `~/.ssh/config` 仅对云端节点、构建机与私有 Git 托管域名开启多路复用，不放进全局 `Host *`，避免干扰带 `ProxyJump` / `LocalForward` 的现场隧道；ControlPath 使用 `%C` 定长哈希，规避 macOS Unix Socket 104 字节路径上限：

```sshconfig
Host dev-node.example.com prod-node.example.com ingress-node.example.com build-node.example.com git.example.com
    ControlMaster auto
    ControlPath ~/.ssh/cm/%C
    ControlPersist 10m
```

- `snapshot.py` 把同主机的 `docker ps` 与 `.env` 读取合并为一条远端脚本，用独立哨兵标记（`__IOT_SNAPSHOT_DOCKER_RC__=` / `__IOT_SNAPSHOT_ENV_RC__=`）严格保留两段命令各自退出码语义（防止 `docker ps` 超时被误当成“无运行容器”）；
- `snapshot_service` 和 `snapshot_group` 用 `ThreadPoolExecutor(max_workers=2)` 并发拉取应用节点主机态与入口节点 Nginx 配置，组快照在内存中一次组装所有实例；
- `deploy-service.py` 与 `stop-idle-service.py` 将目标规划阶段已读出的入口路由直接透传给 `before` 快照，彻底消除重复读取。

实测单次复用 SSH 耗时从 `1.12s` 降至 **`0.098s`（11.4x）**；生产组快照从 `7.88s` 降至 **`0.38s`（20.7x）**；`deploy dry-run` 从 `4.83s` 降至 **`0.58s`（8.3x）**。

### 3. CI / Flow 轮询：原生 HTTP Keep-Alive + 自适应短轮询

**原流程为什么慢**：CI 提速到 29 秒后，`query-build-status.py` 仍每次拉起一个 `curl` 子进程且固定 10–15 秒查一次；前端 Flow 脚本固定 20 秒查一次且操作文档还要求触发 Webhook 后先盲睡 120 秒。此外审计代码时顺带发现：`wait-and-deploy.py` 的 `extract_build_image` 只读了扁平的 `facts.image`，根本没读 `query-build-status.py` 真实输出的 `facts.latest.image`，导致串联编排在真机场景下必然拿空镜像。

**改法**：
- 修复 `wait-and-deploy.py` 的 `facts.latest.image`、`facts.plan.service` 与 `afterSnapshot` 提取逻辑，补齐真实嵌套结构回归测试；
- `query-build-status.py` 改用原生 `http.client.HTTPConnection` / `HTTPSConnection` 实现无代理直连的 `_KeepAliveHttpClient`（`wait` 循环内复用 TCP 长连接，遇到对端断开空闲连接时透明重连一次），轮询步长默认切为 **`2s → 2s → 2s → 3s → 3s → 5s`** 自适应短轮询（调用方显式传 `--poll-interval-seconds` 时仍严格沿用）；
- `query-flow-run.py` 轮询改为 **`3s → 3s → 3s → 5s`**，并删掉文档里“先等满 120 秒”的过时要求（脚本原本就原生容忍初期 `NOT_FOUND`）。

### 4. 部署后等待：新增 `wait-service-ready.py` 替代 150s 定时盲等

**原流程为什么慢**：容器执行 `update.sh` 重建后，之前习惯在会话里挂一个 150–160 秒的固定定时器。服务提前就绪时要白等几十秒，容器崩溃或镜像发错也要等到定时器响才发现。

**核心机制**：新增 `wait-service-ready.py`，每 2 秒通过复用 SSH 发一条综合探测命令（单跳 ~80ms），同时校验四重信号，缺一不放行：
1. **容器运行态与精确启动时间**：`docker ps -a` + `docker inspect` 取 `Running`、`Status`、`StartedAt`、`RestartCount`；容器 `exited/dead` 立即快失败。
2. **`GitVersionInfo.log` 新鲜度与 SHA 校验**：该文件由 Spring `ApplicationReadyEvent` 落盘，脚本校验文件 `mtime >= StartedAt - 5s`，彻底杜绝挂载卷上旧容器残留日志造成误放行；若传入 `--expected-sha`，本次启动落盘后命中不同 SHA 直接快失败。
3. **Spring 启动 / 失败日志**：基于 `docker logs --since "$started_at"` 捕获 `Started .* in .* seconds`，一旦出现 `APPLICATION FAILED TO START` 或 `Application run failed` 立即终止等待并抛出错误行。
4. **入口服务本机健康检查**：有配置端口与 `healthcheckPath` 的服务，直接在远端探测 `http://127.0.0.1:<port><path>` 返回 HTTP 200。

---

## 三、实测成果总账

| 优化项 | 改造位置 | 优化前实测 | 优化后实测 | 提速倍数 |
| --- | --- | ---: | ---: | ---: |
| 本地增量编译（`biz-core` + `svc-erp`） | 删 2 死文件 + `mvnd 1.0.6` | 63–114s | **1.72s**（Wall `1.29s`） | **35–65x** |
| 生产服务组快照（`snapshot prod erp`） | `snapshot.py` 合并 + 2 并发 SSH | 7.88s（7 SSH） | **0.38s**（2 SSH） | **20.7x** |
| 单次云端 SSH 命令（`dev-node`） | `~/.ssh/config` `ControlPersist` | 1.12s（冷握手） | **0.098s**（复用） | **11.4x** |
| 生产部署预检（`deploy dry-run`） | `deploy-service.py` 路由透传 | 4.83s（4 SSH） | **0.58s**（2 SSH） | **8.3x** |
| CI 状态查询与轮询 | `query-build-status.py` keep-alive | 10–20s 轮询 + `curl` | **0.30s/次** + `2s→5s` | **5x+** |
| 部署后就绪等待 | `wait-service-ready.py` 四信号联检 | 150s 固定盲等 | **0.60s 返回 / 0.54s 快失败** | 零超等 |

回归验证：
- 部署脚本 `pytest` 回归套件从 86 个扩充至 **94 个用例，全部通过（12.69s）**；
- 业务仓库删 2 死文件后，架构守卫 `RepoConventionGuardTest` **9/9 通过**（`biz-core` 编译阶段仅耗时 `0.497s`）。

---

## 四、落地时踩到的 4 个真实边界坑

1. **假测试掩盖真 Bug（`facts.latest.image`）**：`wait-and-deploy.py` 旧单测把上游输出 mock 成了扁平的 `facts.image`，导致 `facts.latest.image` 层级遗漏一直未被发现。改完后补了严格匹配上游真实 JSON 结构的回归用例。
2. **`HTTPResponse.read()` 吞掉慢滴流超时**：用 `http.client` 替换 `curl` 后，原有的“服务端每 0.1 秒吐 1 字节、总超时 0.25 秒”回归测试直接失败（跑满 3.2 秒）。原因是 `resp.read(4096)` 走 `BufferedReader.read`，只要单字节间隔小于 socket timeout 就会持续循环拼包，外层截止时间判断进不去。改为 `resp.read1(4096)` 后每个 TCP 分片立即返回核对剩余预算，0.25 秒准点拦截。
3. **`docker ps` 输出格式导致正则锚点失配**：`wait-service-ready.py` 单测全绿，但首次真机冒烟报 `CONTAINER_MISSING`。因为 `docker ps --format '{{.ID}}|{{.Names}}'` 每行以容器 ID 开头，正则错写了行首锚点 `^java2-...`，改为锚定分隔符 `\|java2-<service>([-_][0-9]+)?$` 后恢复正常。
4. **`GitVersionInfo.log` 末尾无换行符粘连分段标记**：真机冒烟虽返回了 `READY`，但 `gitVersion` 里带出 `parseError: invalid version json`——因为该日志文件末尾没有 `\n`，下一条 `echo '__SEC_LOG_CHECK__'` 直接贴在了 JSON 的 `}` 后面。在 `cat` 后补一行 `echo ''` 即彻底解决。另外安装 `mvnd` 时，先建了软链又用重定向 `>` 写包装脚本，穿透覆盖了原二进制造成自调用死循环，删除软链重装后恢复。

---

## 五、代价、边界与遗留项

1. **空闲备机停机超时暂未缩短**：审计中发现停机脚本对已切走流量的备机默认等待 `docker stop` 10 秒优雅退出（合计 ~20s），本次出于保守未改 `-t 3`，仍保留默认优雅停机窗口。
2. **全仓还有 4 个漏网死文件**：扫描脚本在 `svc-admin` 下又扫出 3 个无产出 `.java` 文件（1 个 0 字节空文件 + 2 个全注释配置类），在 `svc-job` 下扫出 1 个全注释配置类。当前在 `svc-admin` 单跑守卫测试时仍会触发 226 个类重编（`mvnd` 耗时 `8.66s`），后续一并清理后可进一步压缩到 ~2.5 秒。
3. **服务本体启动耗时未在此轮解决**：`wait-service-ready.py` 消除的是“多等”和“报错晚发现”，但某核心服务自身仍需 148–167 秒才吐出 `Started Application`，这部分已拆出独立 worktree 专项排查 Spring 启动热点。
