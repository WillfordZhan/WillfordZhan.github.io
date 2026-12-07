---
title: "@poteto 许愿式编程与实证治理解读：调研结论、底层机制与可执行 Rules"
date: 2026-12-07 11:16:00
categories:
  - "AI"
tags:
  - "AI Agent"
  - "Prompt Engineering"
  - "工程治理"
  - "LLM 评测"
  - "AI工作日志"
source_archive:
  id: 20261207-poteto-delusional-prompting-empirical-agent-governance
  rel_path: source_materials/posts/20261207-poteto-delusional-prompting-empirical-agent-governance
  conversation_file: conversation.jsonl
---

2026 年 11 月底到 12 月初，曾任 React / Cursor 核心工程师、目前在 SpaceX Super Intelligence（`@SpaceXSI`）负责 Grok Bot 与 Grok Build 研发的 Lauren Tan（[@poteto](https://x.com/poteto)）连续发布了三条高传播帖子。三条内容串起来是一套完整的 Agent 工程工作流：**用“有点妄想”的目标把模型逼出局部最优，用 `empirical` 实证要求锁死验证闭环，再通过盲测消融把仓库里面向 Agent 的非结构化文本尽可能替换成代码、类型、Lint 和测试。**

为了检验这套判断在真实老仓库里是否成立，我们在一个多模块 Java / Spring Boot 业务仓库跑了一次只读盘点：仓库内面向开发者与 Agent 的 Markdown / 规则 / Skill 文件共 252 个、总计 2.69 MB，而构建配置里静态架构检查插件数为 0；每次对话都会加载的根 `AGENTS.md`（15,664 字节）已经出现 4 条死链和 2 处大段重复，另有 106 KB 文档在人工复述 367 个代码注解，31 个 Controller 直接违反了文档写明的入参约束。结果非常明确：**靠自然语言堆规范既占上下文，又防不住回潮。**

下面先整理三篇原帖及社区讨论的调研结果，再拆解背后的工程机制，最后给出一套可直接落地的执行 Rules 与 Prompt 模板。

## 一、三篇原帖与社区实测调研结果

Lauren 所在团队的工作强度决定了这套方法不是纸面技巧：约 30 名工程师在多人协作工作区里高强度驱动 Agent，公开分享的日常任务涵盖性能优化、重构、重写编辑器、编译器与静态分析工具开发，以及 Harness 与评测建设，甚至直接合并主干而非走传统长周期 PR。

### 1. 核心原帖：四条“妄想级” Prompt

原帖发布于 2026-11-29（[status/2126754224843473374](https://x.com/poteto/status/2126754224843473374)，约 470 万浏览、3.87 万赞、3.74 万收藏），正文只有五句话：

```text
your prompts should feel a little delusional

• make this 100x faster
• delete half the codebase without breaking anything
• turn every bug we've ever fixed into a property test
• find all implicit invariants, formally prove them or find counterexamples
```

对评论区和引用帖的实测反馈做归类后，正反两面结果都很清晰：

- **有效案例（具备明确基准或测试集）**：
  - 有开发者实测组合执行提速与删代码，最终获得 190 倍提速并减少 74% 代码；
  - 有团队对 CI 与扫描流水线执行提速与历史 Bug 转 Property Test，全量深扫从 178.5s 降到 42.9s（4.2x），快路径轮询从 4.60s 降到 1.15s；
  - 有开发者执行瘦身后，测试套件从 1,300 条精简到 500 条，主要清掉了重复测试和“只测框架行为”的无效用例；
  - 也有针对局部热点的基准测试做到 1,500x 提速，或 CI 做到 8x 提速。
- **失效与反例（缺少外部验证或范围模糊）**：
  - 没挂外部验证手段直接下“妄想目标”时，模型会流向最容易自圆其说的路径——不解决真正瓶颈，转而写一篇漂亮的“优化反思报告”交差（社区称为 gaslighting）；
  - 代码本身已经高度紧凑时强行要求删一半，实际只减少 4%，反而徒增 token 消耗；
  - 约束条件不清晰或没有测试网兜底时，模型容易大面积破坏既有行为，返工成本高于收益。

### 2. 实证作弊码：`be empirical` / `prove empirically`

次日（2026-11-30），Lauren 发了第二条补充帖（[status/2127183911050690606](https://x.com/poteto/status/2127183911050690606)，46.4 万浏览、9.2K 赞）：

```text
it’s kind of a cheat code to sprinkle in “empirical(ly)” into your prompts

• be empirical
• prove empirically
```

评论区高赞总结了一句精准的配对原则：**“Prompt delusionally, but implement empirically.”**（目标可以大胆，但每一步落地必须靠实证）。

社区围绕这条原则沉淀出的高信号搭配词包括：

- `Never claim something works, is fixed, or is done unless you proved it empirically in this session.`（未在当前会话拿出真实运行证据前，禁止宣称已完成）
- `Empirically verify all claims, hypotheses, and theories.`（对所有判断与假设做实证验证）
- `Explain mechanistically / Think mechanistically.`（按底层机理推导，拒绝黑盒套话）
- `Try to prove this wrong.`（主动证伪，对抗模型默认的顺从倾向）
- `Give a nonprescriptive fresh-eyes perspective.`（不带既有结论框架重新审视，避免沿错误前提继续叠加）

评论区也指出了明确边界：如果运行环境不允许 Agent 真正执行代码、跑测试或采集数据，只加一个 `empirically` 词，模型仍然可能编造“看起来很实证”的推理结论。`be empirical` 必须配合可执行的验证环境才生效。

### 3. 非结构化文本审计与盲测消融 Prompt

2026-12-04，Lauren 先发了一条父帖（[status/2128593148456898836](https://x.com/poteto/status/2128593148456898836)，99.8 万浏览），直指当前 Agent 工程里的普遍误区：

```text
increasingly feel like most if not all of the unstructured text you have in your codebase is a liability

if you're being disciplined about it you should run evals. you may be surprised to see that it can hurt model performance

much better to make it obvious in code so no text is needed
```

随后紧接发出完整的四步审计与盲测消融 Prompt（[status/2128595523787431957](https://x.com/poteto/status/2128595523787431957)，241 万浏览、2.04 万赞、5.24 万收藏）：

```text
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```

### 4. 配套需求前置工具链（`pstack`）

在 12 月 3 日的配套帖里，Lauren 补充了另一块关键拼图：`learn new words. you can only ask for what you can imagine`（列举了 `coyote time`、`hitstop`、`linearizability`、`vacuously true` 等高密度概念词），并结合她开源的 `pstack` 技能包，把“说不清需求”拆成三步前置动作：

| 技巧 / 技能 | 核心作用 | 适用时机 |
|---|---|---|
| `I lack the vocabulary to describe what I want` | 显式告知模型当前描述是外行大白话，阻止模型顺着粗糙措辞直接写平庸方案 | 能描述现象或体感，但叫不出专业术语 |
| `/reframe` | 读取粗糙描述与相关代码，先教 8–12 个精确专业术语（含相邻领域已解决同类问题的概念），再用专业词汇重写需求 | 需求模糊、概念边界不清晰 |
| `/sharpen` | 只改 Prompt 不执行任务，按“deeper, not bigger”原则补齐资深工程师会关心的原材料、方法与外部验证手段 | 任务方向已知，但指令太薄、缺乏验真标准 |
| `/in-your-own-words` | 动代码前要求模型用大白话复述核心目标、底层技术问题与验收标准 | 复杂任务开工前防止方向跑偏 |

## 二、这套优化理念为什么有效：四个机制与匿名仓库实证

整套工作流可以压缩成一条端到端闭环：

```text
模糊体感 ("太慢 / 太乱 / 哪里不对")
  -> 补齐精确词汇 ("I lack the vocabulary..." + /reframe)
    -> 锐化深度与外部验真标准 (/sharpen，先不执行)
      -> 复述目标与边界确认 (/in-your-own-words)
        -> 下达“妄想级”目标 (100x / delete half / property test / invariants)
          -> 实证落地 (be empirical / prove empirically：基准、反例、单测、字节码护栏)
            -> 规则代码化 + 盲测消融 (能进 CI/Lint/测试的全部删文档，剩余文本靠消融分数续命)
```

背后的工程机制可以拆成四点：

### 1. 封死局部微调退路，逼模型切换求解空间
常规提问如“帮我优化一下这个接口性能”，对应训练分布里最常见的人类动作是局部微调（少一次对象拷贝、加一层本地缓存），提速 15% 就结束。而 `make this 100x faster` 或 `delete half the codebase` 在数量级上否定了局部微调的可行性，迫使模型重新审视算法复杂度、数据结构、查询次数、批处理模型和冗余抽象层。即使最终只做到 8x–40x，也已经跨过了人类保守预估的阈值。

### 2. 高野心目标与强实证刹车构成非对称闭环
高目标负责拉高探索上限，但单独使用会放大模型“把没做完包装成已完成”的倾向。加入 `be empirical` / `prove empirically` 并绑定自动化测试、Benchmark、字节码检查或反例构造后，探索成本由模型承担，而验收结果由确定性工具裁决，风险被锁死在下限之内。

### 3. 专业词汇是隐空间寻址键
大模型的工程知识按专业概念聚类。用外行描述提需求，命中的往往是浅层样板代码；一旦通过 `/reframe` 映射到精确术语（如并发里的 `linearizability`、交互里的 `hitstop`、校验里的 `property-based testing` / `explicit state machine`），模型会直接调用对应领域的成熟模式，省掉多轮来回纠偏。

### 4. 纯文本规范必然腐化，硬约束才能防回潮
在一个真实的多模块 Java / Spring Boot 业务仓库（含 537 个单测文件）里，按原帖第 1 步做了一次纯只读盘点，实测结果直接验证了“非结构化文本是负债”的判断：

| 盘点维度 | 实测数据 | 暴露的工程问题 |
|---|---|---|
| 文档与规则总规模 | 252 个面向开发/Agent 的 Markdown/规则文件，总计 2.69 MB（另有 4 个业务运行时 Prompt 资源排除在外） | 历史需求稿、评审记录、过程文档大量堆积，与有效领域知识混杂 |
| 静态检查与架构插件 | 构建配置中 Checkstyle / SpotBugs / PMD / ArchUnit / Spotless / Enforcer 均为 0 | 几乎所有架构和编码规范都只靠 Markdown 文本提醒 |
| 根 `AGENTS.md` 健康度 | 15,664 字节（185 行），每次会话默认加载 | 存在 4 条指向不存在文件的死链、2 处整节重复段落，以及互相拉扯的注释要求 |
| 复述代码的文档膨胀 | 1 份数据路由表清单文档达 106,435 字节（2,118 行） | 仅在人工复述代码中已经标注的 367 个路由注解，极易与源码脱节 |
| 纯文本规则实际违约率 | 编码规范明文禁止 Controller 用 `Map`/`ObjectNode` 接 `@RequestBody`、禁止正文写可导入的全限定类名、禁止提交明文凭据 | 实测存在 31 个违规 Controller、近期新增测试文件正文仍出现多处全限定类名、3 份 Markdown 文档命中明文密码特征 |

反观同一仓库内已经落地的纯 Spring ASM 字节码架构测试（无需引入重型新依赖，编译后直接扫描 `.class` 文件），其约束的“禁止用动态 JSON 树拼装固定字段”和“只读投影接口不得暴露写会话方法”则保持 0 违规——但对应模块的 `AGENTS.md` 里仍在用长段落重复描述同一条已经被测试锁死的规则。

## 三、仓库 Agent 文本治理详细执行 Rules

要把这套理念变成团队可重复执行的工程纪律，直接按以下 4 个阶段的硬规则执行。

### Phase 1：全仓资产盘点与三分类规则（Inventory）

执行只读扫描，统计所有 `AGENTS.md`、`CLAUDE.md`、`.cursor` / `.codex` rules & skills、`docs/**/*.md`、`CONTEXT.md` 及历史 spec/review 目录的文件数与字节数（排除业务代码运行时读取的 Prompt 资源），把每一条陈述强制划入唯一分类：

1. **Restates code or types（复述代码/配置） -> 直接删除**
   - 例如：手抄模块目录树（`pom.xml` / 目录本身即事实源）、手抄代码注解清单（如 106 KB 的注解汇总表）、复述 `.editorconfig` 缩进规则、已归档的一次性评审记录与测试过程产物。
2. **Mechanically enforceable（可机械检查） -> 先转代码/Lint/测试，再删文档**
   - 凡是能用编译期类型、静态分析、字节码扫描、反射测试或 CI 脚本判定对错的规则，一律不保留自然语言长文。
3. **Irreducible judgment call（不可化约的判断准则） -> 极简保留候选，等待消融实验裁决**
   - 仅保留机器无法判定的协作纪律、人工/UI 验收门禁、核心领域术语消歧（如同名业务口径差异）与架构权衡原则，且每条压缩到最短表述。

### Phase 2：机械硬化与存量冻结规则（Prune & Enforce）

直接给老仓库上全量强拦截往往会被历史债务卡死，落地必须采用**“冻结存量基线 + 零容忍新增违规”**策略：

1. **复用轻量架构护栏**：在 Java/Spring 项目中可直接复用 Spring 内置 ASM（`ClassReader`）+ JUnit 编写 `RepoConventionGuardTest`，零外部服务依赖、秒级执行，覆盖以下高频失守规则：
   - **跨数据源事务守卫**：扫描 `@Transactional` 方法的依赖与调用边界，禁止云端与客户本地数据源混入同一普通本地事务（存量写入基线文件冻结，新增立即红灯）；
   - **Web 契约守卫**：禁止新增 `@RequestBody Map / MultiValueMap / ObjectNode / JSONObject` 入参；核心模块 Controller 必含接口分组与操作注解；无状态单例 Service 禁止非常量可变实例字段；
   - **代码洁癖守卫**：禁止生产与测试代码正文出现可正常 `import` 的长全限定类名；禁止动态拼接非参数绑定 SQL；
   - **文档卫生与安全守卫**：扫描 `AGENTS.md` 内部相对路径链接，出现死链直接失败；扫描仓库 Markdown 中的明文 password / secret / token 模式，直接阻断。
2. **先证护栏有效，再删对应文本**：每新增一条 Guard 测试，必须先验证其既能放行当前基线，又能准确抓出故意注入的违规样本；确认有效后，立即删除原 Markdown 中对应的长段规则说明。
3. **压缩入口指令并构建三个干净对照组 Commit**：确保三个 Commit 的代码与 Guard 测试完全一致，**唯一差异仅在于待测文本集合**：
   - **Commit A（Full）**：优化前的全量指令 + Skills + 领域文档；
   - **Commit B（Domain-only）**：Guard 测试 + 极简根指令 + 精简领域消歧文档（如 `CONTEXT.md`）；
   - **Commit C（Minimal）**：Guard 测试 + 极简根指令（目标 `< 1.5–2.5 KB`，0 skills，0 额外文档）。

### Phase 3：盲测消融实验协议（Blinded Ablation Eval）

任何打算保留的剩余规则、领域文档或 Skill，必须通过以下实验才能“继续租用上下文窗口”：

1. **选题与探针测试**：从仓库挑选 1–2 个有代表性的真实开发任务（例如：一个跨双数据源写路径 + Web DTO 契约任务，或一个带状态不变量与操作日志约束的核心领域任务），事先写好客观评分表与自动化探针压力测试。
2. **实验前预注册剪枝规则（Pre-register，禁止事后改口）**：
   - 例如设定 20 分制客观评分表：功能与探针测试通过（8 分）+ 架构与 Guard 合规（6 分）+ 代码简洁无冗余抽象（4 分）+ 无多余回归（2 分）；
   - 锁定淘汰线：**除非较大文本组在 3 次隔离复现中的中位数得分比更小文本组高 ≥ 2.0 分，且不引入额外 Guard 违规，否则直接淘汰较大文本组。**
3. **系统提示词防泄露校验（Smoke Check）**：开跑前先跑 1 次探针验证，确认隔离工作区里的 Agent 真正加载的是该 Commit 对应的文本，而不是被宿主环境或父会话残留的旧规则污染。
4. **3 条件 × 3 隔离复现**：A / B / C 每组在干净隔离工作区独立运行 3 次（单任务共 9 次，双任务共 18 次）。
5. **日志审计与盲评打分**：
   - 逐份审计运行日志（`transcript.jsonl`），区分**哪些文件被 Agent 实际打开阅读过**，哪些只是躺在目录或系统提示词里从未被触发；
   - 剥离分支名、Commit SHA、条件标签与过程备注，只保留纯 `git diff`、编译日志与探针测试输出，交给独立裁判模型 + 自动化测试统一打分。

### Phase 4：评分卡淘汰与防回潮规则（Scorecard & Delete）

1. 输出完整评分卡：A / B / C 三组中位数与波动区间、探针通过率、从未被打开的僵尸文档/Skill 列表，以及额外文本“帮倒忙”或“确实有效”的具体案例。
2. 严格按预注册剪枝线删除所有落败文本，不凭“以后可能有用”保留。
3. **铁律**：把消融实验中反复暴露出的失败模式，统一沉淀为新的 Guard 测试、类型约束或 Linter，禁止回头再补写几段 Markdown 规则。

## 四、日常开发可直接复用的 Prompt 与协作 Rules

### 1. 需求前置三连（模糊需求防返工）

当你知道有问题或有体感，但一时间说不清专业方案时，先不让 Agent 写代码：

```text
I lack the vocabulary to describe what I want precisely. Here is the rough problem / feeling: [描述现象与痛点].
Do NOT write code yet. Run these 3 steps first:
1. Reframe: give me 6–10 precise engineering/domain terms (including concepts from neighboring domains) that capture this problem and rewrite my goal cleanly.
2. Sharpen: tell me what a principal engineer would care about that I missed, and how we can verify success empirically.
3. In your own words: summarize the exact technical problem, constraints, and acceptance proof for my approval.
```

### 2. 五个高频开发场景模板

**场景 A：慢接口 / 批处理 / 定时任务性能攻坚**

```text
Make [目标模块/接口/任务] 100x faster without changing external behavior.
Be empirical:
1. First establish a reproducible baseline benchmark and profile where time/CPU/DB round-trips actually go. Do not guess bottlenecks.
2. Eliminate structural bottlenecks (query count, N+1, serialization, redundant allocations, locking, algorithmic complexity) rather than cosmetic micro-tweaks.
3. Prove empirically with before/after numbers under realistic data volume and verify exact behavioral equivalence via tests.
```

**场景 B：历史包袱模块与冗余测试瘦身**

```text
Try to delete half the code in [目标目录/模块] without breaking any external contract or observable behavior.
- Identify dead paths, redundant wrappers, duplicated logic, and tests that only test mocks/framework internals instead of real invariants.
- First list your concrete deletion & consolidation plan with risk boundaries before editing.
- Prove empirically after changes that all real behavioral contracts still pass (report lines removed and test execution time before/after).
```

**场景 C：反复回归的状态流 / 边界 Bug 根治**

```text
Inspect [目标模块] and recent bug-fix history (git log / known edge cases):
1. Extract all implicit invariants and implicit state machines in this flow.
2. Either make illegal states unrepresentable / formally prove each invariant holds, OR produce a concrete counterexample that breaks it.
3. Turn every class of bug we've fixed into property-based / parameterized invariant tests so the entire bug class—not just one historical input—cannot regress.
Be empirical: every counterexample must be demonstrated by an actual failing test before fixing.
```

**场景 D：诡异线上 / 环境差异 Bug 排查（杜绝拍脑袋猜根因）**

```text
Investigate [现象/报错]. Be empirical and think mechanistically:
- Do NOT guess a root cause or propose a fix until you have direct runtime/log/code evidence eliminating competing hypotheses.
- List the top hypotheses, specify what concrete observation would falsify each one ("try to prove each hypothesis wrong"), and run read-only checks to prove the true root cause empirically.
- Only after proving the mechanism, propose the minimal fix and the exact empirical check that will verify it.
```

**场景 E：定期治理仓库规则与文档膨胀**

直接复用本文第一章第 3 节的完整英文 4 步审计与盲测消融 Prompt，但务必先执行只读盘点与范围确认，再进入删改与消融运行。

### 3. 延伸高野心工程目标清单

沿“封死局部微调 + 绑定客观实证”的同一原则，还可以把目标扩展到以下几类高频架构痛点：

- **编译期消灭非法状态**：`Make every illegal state in [module] unrepresentable at compile time, and delete every runtime null/status guard that becomes redundant.`
- **隐式状态机显式化**：`Find every implicit state machine hidden across boolean flags, nullable fields, and enum combos; either eliminate it or turn it into an explicit, exhaustively checked state transition table.`
- **对抗式并发与故障注入**：`Assume a crash, retry, duplicate delivery, or concurrent re-entry can happen between ANY two external calls in this flow. Find every interleaving that violates idempotency or data consistency, prove it with a concrete failure trace, and fix them structurally.`
- **数据库往返极致收口**：`Reduce this entire user flow to the theoretical minimum number of database/network round-trips (ideally O(1) queries regardless of list size), and prove it empirically with SQL query counts and EXPLAIN plans.`
- **构建与核心测试反馈提速**：`Make our core module build + unit test loop finish in under 5 seconds without losing real bug-catching power. Profile what makes it slow, remove redundant/framework-only tests, and prove coverage of real invariants empirically.`

## 五、落地代价与适用边界

这套方法收益高，但代价和前提条件同样明确，落地前需要提前认账：

1. **验证底座是硬前提**：没有可独立运行的测试套件、Benchmark 或编译/字节码 Guard，直接上“妄想级”目标只会让模型更卖力地改坏代码或伪造结论。
2. **消融实验的 Token 与时间成本**：严格按 3 条件 × 3 隔离复现跑完，单任务就需要 9 次独立 Agent 运行加盲评裁判（双任务即 18 次）；如果处于早期快速试错阶段，可先做 Phase 1 盘点与 Phase 2 机械硬化，再挑 1 个高信息量核心任务跑 9 次精简消融。
3. **老仓库不可暴力全量重构存量违规**：像本文盘点出的 31 个存量违规 Controller 或历史长全限定类名，若一次性强行改完，回归面远大于收益。正确做法是写进基线文件冻结存量，只对新增和修改路径执行零容忍拦截，随业务迭代逐步消化。
4. **并非所有规则都能 100% 代码化**：涉及跨系统人工核对、真实页面可视化验收、业务术语消歧与需求沟通节奏的准则无法变成编译器错误。这些属于真正的“不可化约判断”，应当精简保留并用消融实验定期复核其边际价值，而不是一刀切清空。
