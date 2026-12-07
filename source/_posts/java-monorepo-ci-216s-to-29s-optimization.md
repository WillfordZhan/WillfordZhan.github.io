---
title: "多模块 Java CI 构建从 216 秒压到 29 秒：逐秒取证、两个死文件与 Docker 29 竞态踩坑复盘"
date: 2026-12-07 16:30:00
categories:
  - "AI"
tags:
  - "CI/CD"
  - "Maven"
  - "Docker"
  - "性能优化"
  - "AI工作日志"
source_archive:
  id: 20261207-java-monorepo-ci-216s-to-29s
  rel_path: source_materials/posts/20261207-java-monorepo-ci-216s-to-29s
  conversation_file: conversation.jsonl
---

一个 27 个 Maven 模块、4,929 个 Java 文件、每次产出 9 个 Spring Boot 镜像的多模块后端仓库，最近推送 `dev` 分支在自建构建机（`build-node-2`）上的单次构建耗时稳定在 **180–216 秒**，高峰甚至抖动到 **298–362 秒**。

最初的直觉是“推 `dev` 前单测本地已经跑过，CI 跳过单测应该就能砍掉一大截”。但直接上构建机抓完完整构建日志和上报库数据后，发现这个假设完全错了：**单测耗时本来就是 0 秒**。真正拖垮速度的是一套被 `clean`、Swap 抖动、2 个不产出 `.class` 的死 `.java` 文件、以及 9 个镜像串行拷贝制镜叠加出来的问题。最终做完脚本级与增量构建改造后，**全量 9 服务热缓存构建从 216 秒压到了实测 29 秒（-86.6%）**。

先放本次排查与改造的交互式可视化看板（可直接切换四个标签页查看阶段瀑布图、取证链路、依赖图影响面模拟器和踩坑总账）：

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>实战可视化看板：</strong>216s → 29s 耗时瀑布 × 5 步取证链路 × 动态依赖图模拟 × 踩坑总账</span>
    <a href="/demos/java-monorepo-ci-optimization/ci-pipeline-visualizer.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/java-monorepo-ci-optimization/ci-pipeline-visualizer.html" title="Java 多模块 CI 构建从 216s 到 29s 全链路可视化" loading="lazy" style="width:100%;height:clamp(600px,78vh,820px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

---

## 一、取证：216 秒到底花在了哪？

查看构建机历史记录表和当天 49,292 行构建执行日志（`app.log`），首先排除了单测假设：构建脚本里执行的本来就是：

```bash
mvn -T 1C clean package -DskipTests=true -Dmaven.test.skip=true -P dev
```

全部 27 个模块在日志里均打印 `Not compiling test sources` 和 `Tests are skipped.`。把当天 15:35（216s）与 09:45（180s）两次构建逐秒拆开后，耗时结构非常清晰：

```text
总耗时 216s（15:35:01 -> 15:38:39，单测 = 0s）
  ├── 1. Git 拉取 + 9 次串行状态上报 ..................  ~7s (3%)
  ├── 2. Maven 全量 clean package ..................... 103s (48%)  [09:45 为 82s]
  │      ├── 关键路径：核心库 biz-core（3,037 文件）单模块占 52s–68s
  │      ├── 下游最长：svc-erp 27.6s / svc-pda 23.5s / svc-admin 20.7s
  │      └── 附带编了 3 个并不部署的启动模块（合计 ~21s CPU/IO 开销）
  ├── 3. 9 个 Docker 镜像【完全串行】构建 ............. ~72s (33%)
  │      ├── 逐个 cp -f 复制 206–280MB fat JAR（合计 1.86 GB 磁盘写入）
  │      ├── 每个服务硬编码 sleep 1（9 个服务白睡 9 秒）
  │      └── 串行 9 次 docker build：传 230MB 上下文 + 容器内起 JVM 解压分层
  └── 4. 9 个镜像分 5+4 两批并发 push ................. ~34s (16%)
```

两个意外的底层事实也同时浮出水面：

1. **资源错配 + 工具闲置**：这台虚拟机配了 16 核 CPU，但物理内存只有 **7.7 GiB**，日常 Swap 已经常驻 **4.5 GiB**。脚本用 `-T 1C` 满开 16 个 Maven 线程直接把内存挤进 Swap，这是构建耗时在 135s–298s 剧烈抖动的直接原因；同时机器的 `/data/bin/mvnd` 下明明早就装好了 Maven Daemon 1.0.2，脚本却一直在跑冷启动的 `/usr/bin/mvn`（3.8.7）。
2. **Docker 占了近一半时间**：9 个服务镜像串行执行，仅拷贝 1.86 GB fat JAR、9 秒 `sleep 1` 和 9 次容器内启动 JVM 跑 `layertools extract` 就吃掉了 ~72 秒。

---

## 二、最隐蔽的根因：两个死文件让 Maven 增量编译彻底失效

按照常规思路，去掉无条件 `clean`、切到 `mvnd` 增量构建，没改到的 3,037 文件核心库 `biz-core` 应该 1 秒跳过。但真正在构建机上做无改动二次构建实测时，结果很反常：

- `svc-pda`、`svc-app`、`svc-iamp` 等全部打印 `Nothing to compile - all classes are up to date`，`svc-pda` 直接从 **23.5s 降到 1.78s**；
- 但代码零改动的 **`biz-core`（41.5s）和 `svc-erp`（10.2s）每次依然报 `Changes detected - recompiling the module!`**。

在构建机上写一段 10 行 Python 比对 `src/main/java/*.java` 与 `target/classes/*.class` 的映射关系，立刻抓出两个漏网之鱼：

- `biz-core` 下有一个 **0 字节空文件**（`DeadQueryVo.java`）；
- `svc-erp` 下有一个 **369 行全部被 `//` 注释掉的文件**（`CommentedPluginController.java`）。

`maven-compiler-plugin` 在增量判定时会检查每个 `.java` 是否有对应的 `.class` 输出；只要模块里躺着一个不产出 `.class` 的死 `.java` 文件，整个模块就会被永久判为过期，每次把 3,037 个文件全部重新过一遍 `javac` + Lombok。

---

## 三、落地方案：动态依赖图增量 + 无竞态三段式制镜

本次改造全部收口在构建机脚本侧（`plan_build.py`、`build.sh` 与单阶段 `Dockerfile`），无需强推业务仓库改动即可立即生效，并提前做了原文件备份。

### 1. 启用 `mvnd install` + 实时 `pom.xml` 依赖图规划

构建脚本把 `mvn -T 1C clean package` 改为 `mvnd -T 6 -Dmvnd.maxHeapSize=3G install`，配合 `plan_build.py` 在每次构建前实时解析仓库所有 `pom.xml` 的传递依赖，并对比上次成功构建记录（`.build_state`）：

- **复用 `~/.m2` 彻底绕开死文件重编**：由于改用 `install`，未变动的上游模块（如 `biz-core`）已经稳定躺在本地仓库中；当 `dev` 分支只改动 `domain-mfg` 或 `svc-erp` 时，`-pl` 只传入受影响模块（如 `domain-mfg,svc-erp,svc-pda`），不把未改动的 `biz-core` 放进本次 Reactor，直接跳过 50 秒以上的重编。
- **裁剪非部署模块**：计算 9 个可部署服务的上游依赖闭包，自动剔除仓库里 3 个不参与镜像构建的启动模块。
- **忽略非生产变更**：因 CI 本身跳过测试，`/src/test/` 与纯文档目录变更不触发业务库重编。
- **同提交切 `release/*` 秒级重打包**：日常刚推完 `dev` 紧接着合入同 SHA 的 `release/<yyyyMMdd>` 时，直接命中 `same_commit_services` 模式，仅对 9 个服务模块执行 `git.json` 刷新与 `spring-boot:repackage`。
- **安全护栏与自动回退**：遇到 `pom.xml` 变更、生产源码删除/重命名、缺少上次基线、或设置 `FORCE_FULL_BUILD=1` 时自动执行全量 `clean install`；`release/*` 分支始终构建推送全部 9 个服务；若增量构建意外失败或缺少目标 JAR，脚本自动回退一次全量 `clean install`。

### 2. 单阶段 Dockerfile + 宿主机并发解压

原两阶段 Dockerfile 每次都要把 200–280MB 的 fat JAR 传进 Docker build context，再在容器里启动一次 JVM 跑 `layertools extract`。改造后：

- 直接在宿主机上用构建机已有的 JDK 对 `target/*.jar` 原地 4 路并发解压到各服务工作目录的 `extracted/`，并执行 `touch -d @0` 保持文件时间戳归零（确保 `dependencies/` 层哈希稳定，继续命中 Registry 的 `Layer already exists`）；
- 删除历史遗留的 `app.jar` 和 `sleep 1`，彻底省去 1.86 GB 磁盘拷贝与 9 秒空等；
- `Dockerfile` 精简为纯单阶段 `COPY`：

```dockerfile
FROM registry.example.com/public/eclipse-temurin:11-release

WORKDIR /app

COPY extracted/dependencies/          /app/
COPY extracted/snapshot-dependencies/ /app/
COPY extracted/spring-boot-loader/    /app/
COPY extracted/application/           /app/
COPY entrypoint.sh                    /app/

ENTRYPOINT [ "/bin/bash", "entrypoint.sh" ]
```

---

## 四、上线实测踩到的两个真实坑

### 坑 1：Docker 29 同仓库并发 `build` + `push` 触发 Manifest 竞态

第一版改造时，我把每个服务的 `extract → docker build → docker push` 打包成单个 worker 丢进 4 路并发池，期望制镜和推送重叠提速。结果实测 9 个服务里只有 1 个成功，其余 8 个在 `docker push` 时报错：

```text
image with reference registry.example.com/private/cloud-service:svc-erp-dev was found but does not provide any platform
```

原因在于 9 个服务共用同一个镜像仓库名（仅靠 Tag 区分），在 Docker 29.1.3 的 containerd 镜像存储下，并发 `docker build` 写入同一仓库索引与并发 `docker push` 读取索引发生了竞态。

**改法**：把镜像阶段拆成清晰的无竞态三段式：
1. **Phase A**：宿主机 4 路并发 `layertools extract`（不碰 Docker daemon）；
2. **Phase B**：顺序执行单阶段 `docker build`（因为分层已解压且基础依赖层命中缓存，单个服务实际只要 **0–1 秒**，9 个加起来只要 4 秒）；
3. **Phase C**：所有 `docker build` 全部结束后，再全量并发 `docker push` 并上报 `SUCCESS`。

### 坑 2：首轮推送耗时 125 秒，次轮骤降到 3 秒

切到三段式后的第一次完整推送，Maven 已经降到 21.7 秒，但 8 个服务的 `docker push` 竟然花了 96–129 秒，唯独前一次已经推过的 `svc-job-admin` 只用了 1 秒。

核对层摘要发现：旧两阶段 Dockerfile 在容器内以 `root (0:0)` 解压，新方案在宿主机以构建用户 `(1000:1000)` 解压，导致每个服务 ~200MB 的 `dependencies/` 层元信息变化，第一轮不得不向镜像仓库冷上传总计约 **1.6 GB** 的基础依赖层。这一轮推送完成后，所有新基础层进入 Registry 缓存，紧接着跑下一轮验证时全部命中 `Layer already exists`。

---

## 五、实测结果与收益边界

热缓存稳态下的全量 9 服务实测输出如下：

```text
[PLAN] mode=same_commit_services clean=0 services=9/9
[INFO] Total time:  13.102 s (Wall Clock)
[TIMING] maven=13s
[TIMING] extract=8s docker_build=4s docker_push=3s docker+push=15s total=29s
```

同时对新构建的 `svc-erp-dev` 镜像执行了容器内校验，确认 `/app` 目录分层、`entrypoint.sh` 与 `/app/BOOT-INF/classes/git.json`（含当前分支与构建时间）与原版完全一致。

按真实研发场景拆分后的耗时表现：

| 场景 | 优化前（实测） | 优化后 |
| --- | ---: | ---: |
| 同提交切 `release/*` / 仅改文档或测试（全量 9 服务） | 145–180s | **实测 29s** |
| `dev` 改动局部业务模块（未改 `biz-core`，如仅影响 2/9 服务） | 180–216s | **预计 25–45s** |
| 改动核心库 `biz-core`（3,037 文件，影响 8/9 服务） | 180–216s | **预计 80–100s** |
| 改动 `pom.xml` / 删除源码 / `FORCE_FULL_BUILD=1` 全量 `clean` | 180–216s | **预计 120–140s** |

---

## 六、代价与待补事项

1. **增量状态维护成本**：新增了 `plan_build.py` 与 `.build_state` 状态文件。虽然内置了删除/重命名检测、`pom.xml` 变更检测和失败自动回退全量 `clean install`，但如果在构建机手工动过 `code/` 目录下的产物，建议带 `FORCE_FULL_BUILD=1` 跑一次刷新基线。
2. **业务仓库遗留的 2 个死文件**：构建机侧通过 `-pl` 绕开了它们对局部改动的拖累，但本地开发做增量编译时依然会中招，后续应在业务仓库中直接清理掉这 2 个不产出 `.class` 的 `.java` 文件。
3. **虚拟机内存瓶颈未根治**：`mvnd -T 6` + `-Dmvnd.maxHeapSize=3G` 缓解了 16 线程挤爆 Swap 的抖动，但 16 核机器仅配 7.7 GiB 物理内存仍是硬伤，长期看仍建议在宿主机将这台构建机内存扩至 16–24 GiB。
