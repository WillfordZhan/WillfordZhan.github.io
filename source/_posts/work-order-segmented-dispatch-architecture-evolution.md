---
title: "工单分段下发与排程架构设计：从多维聚合到零债快捷组的四次思维收敛"
date: 2026-12-05 03:30:00
categories:
  - "制造系统"
  - "APS设计"
tags:
  - "MES"
  - "APS"
  - "工单下发"
  - "排程架构"
  - "BOM"
  - "架构设计"
source_archive:
  id: 20261205-work-order-segmented-dispatch-architecture-evolution
  rel_path: source_materials/posts/20261205-work-order-segmented-dispatch-architecture-evolution
  conversation_file: conversation.jsonl
---

制造执行系统里，原有工单下发只开放了两个口子：**按日期下发**（把某一天的全厂预排草稿一次转正）和**按整张工单下发**。一旦进入前后道节奏截然不同的工厂——例如某消失模铸造厂里「白模成型 + 粘涂烘干」产能充裕、适合按交期倒排，而「熔炼浇注」产能受限、必须按合金材质与炉容凑炉——这两种粗粒度下发方式会立刻失效：整单倒排会给浇注排出不可执行的日期，按日下发又会把尚未齐套或无需提前派发的后道工位一起推给现场。

围绕“如何支持工单分段预排与多维下发”，本次架构设计先后经历了四次关键收敛：从**「前端多维聚合 × 统一后端下发内核」**定调，到辨析**「BOM 套子 BOM vs 单 BOM 分工序下发」**的建模边界，再经受**「不同工厂瓶颈位置漂移」**的泛化拷问，最终主动拿掉核心资源表里的**「人工静态瓶颈」**字段，落回到零领域债的**「单 BOM + 统一 `DispatchScope` 内核 + 常用快捷分组（做法 A）+ 方案 A 统一工作台与四重防漏护栏」**。文内完整保留了讨论过程中产出的 7 套可交互原型，可直接在页面内点选推演。

## 1. 缘起与第一层定调：多维聚合前端 × 统一后端内核

最先摆在桌面上的需求很直接：不同工厂的计划习惯差异极大，除了既有的「按日下发」和「按整单下发」，还需要评估增加两类能力：

1. **按工序下发 / 按工单选工序下发**：生产时先排前几道工序，后续工序等毛坯产出后再排；下发任务时只发前几道，后道暂不排或留在草稿里。
2. **按机器组 / 工位组下发**：车间按工段自治，先下发造型组、浇注组等前道班组的任务，机加组、清理组后续再单独下发。

在动手画页面前，先核对了制造排程模块现有的范围下发链路（`POST /preview/task-schedule-dispatch` → `POST /commands/dispatchTaskScheduleScope`，核心收敛在 `ScopedScheduleDispatch`）。这条链路本质上已经是一条标准化的 5 步执行流水线：

```text
  前端定制 / 聚合层（按工厂习惯启用 1~N 种视图）
  ┌──────────────┐ ┌────────────────┐ ┌───────────────┐ ┌───────────────┐
  │  按日下发页   │ │ 工单选工序视图 │ │ 工位组看板视图 │ │ 跨单标准工序页 │
  └──────┬───────┘ └───────┬────────┘ └───────┬───────┘ └───────┬───────┘
         └─────────────────┴────────┬─────────┴─────────────────┘
                                    ▼  统一产出多维过滤谓词 DispatchScope
  ┌─────────────────────────────────────────────────────────────────────┐
  │ 统一后端内核（ScopedScheduleDispatch，零重复业务规则）               │
  │  1. FILTER   : 从 ScheduleModel.drafts 圈选本次待发 TaskScheduleEntry│
  │  2. VALIDATE : prepareSavedPortions(余量) + validateScopedCoverage  │
  │                (前道覆盖) + ScheduleDateConstraints(日期队列防死锁) │
  │  3. PREVIEW  : 按 日期×工位组×工位 返回变更前后队列、阻断原因与 token │
  │  4. APPLY    : DispatchTasks.apply 转正式 Job，未选草稿自动拆留原批  │
  └─────────────────────────────────────────────────────────────────────┘
```

这意味着架构上完全不需要为每家工厂另起炉灶写多套下发逻辑：**后端下发内核保持完全一致，所有前端视图的差异只在于生成给后端的过滤谓词 `DispatchScope` 不同**。原有 `DispatchScope` 只接受二选一的 `scope = day | work`，只需泛化为统一的多维组合谓词即可：

```json
{
  "scope": "work",
  "workIds": ["10086", "10087"],
  "partIds": ["P-01-制芯", "P-02-造型", "P-03-浇注"],
  "machineGroupIds": ["MG-造型组", "MG-浇注组"],
  "dateRange": ["2026-12-05", "2026-12-06"]
}
```

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 1：</strong>统一后端内核 × 四种下发模式可行性全景（点击卡片查看 DispatchScope 契约）</span>
    <a href="/demos/work-order-segmented-dispatch/dispatch-modes-overview-01.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dispatch-modes-overview-01.html" title="统一后端内核与四种下发模式可行性全景" loading="lazy" style="width:100%;height:clamp(560px,74vh,780px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

### 四种下发模式的可行性辨析

把四种模式逐一映射到领域模型和既有代码后，它们的可行性与隐藏约束差异很清晰：

| 下发模式 | 可行性 | 后端改造成本 | 核心语义与工程约束 |
| :--- | :--- | :--- | :--- |
| **① 按日期下发** | 已落地 | 无（复用 `scope=day`） | 粒度偏粗；同日混入未备料工单时难以剔除，但可附加可选 `machineGroupIds` 做到“按日 × 按组” |
| **② 按工单 + 可选工序** | 极高 | 低（`scope=work` 增可选 `partIds`） | 预排阶段利用 `TaskCascade` 沿工序树向下求前道闭包，只选中间工序作入口即可做到“前几道先排、后道暂不排”；下发阶段已排未选的草稿自动留在原批次 |
| **③ 按机器组 / 工位组** | 极高 | 低（`TaskScheduleEntry` 已有 `machineGroupId`） | 预览队列本就按工位组排序分组；**必须叠加日期窗口**（如今日/近两日），否则一键发出未来数周草稿会让工位终端任务列表过载；同时需注意同一工位组可能跨工序复用 |
| **④ 跨工单按标准工序** | 中等（需定口径） | 中（需按标准工艺定义 `processId` 聚合） | 容易与“单工单前 N 道”混淆；不同产品节点展示名（`nodeName`）常被改名，不能按文本聚合；存在循环工序或同名多道工序（如一次/二次热处理、粗车/精车）时聚合口径容易歧义 |

这次辨析厘清了一个重要认知：现场口头常说的「按工序下发」，80% 的真实诉求其实是**“单工单内先排发前几道，后几道暂不排”**（本质是 ② 按工单选工序）或者**“先发前道班组，后道班组过两天再发”**（本质是 ③ 按工位组下发），而不是真正要跨几十张工单按标准工序名盲目合并。

### 三套前端视觉交互原型对比

在统一后端内核定调之后，围绕“如何既贴合不同工厂操作习惯，又控制前端维护成本”，先拉出三套差异明显的视觉原型做直观对比：

1. **方案 A · 统一任务下发中心（可配置聚合视角）**：一个统一工作台，顶部通过工厂配置决定展示哪些聚合视角 Tab（`按工单（可选工序）` / `按工位组` / `按日期` / `按工序`），左侧按所选维度展示待发草稿并支持快捷勾选，右侧常驻同一块队列影响预览区与确认按钮。
   - **取舍**：前端只有一套框架，维护与迭代成本最低；不足是对只需要极简单一视角的工厂来说，界面信息密度偏高。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 2（方案 A）：</strong>统一任务下发中心 · 可配置聚合视角与右侧常驻队列预览</span>
    <a href="/demos/work-order-segmented-dispatch/dispatch-plan-a-unified-hub-02.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dispatch-plan-a-unified-hub-02.html" title="方案 A：统一任务下发中心" loading="lazy" style="width:100%;height:clamp(540px,72vh,760px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

2. **方案 B · 工厂专属定制轻页面 + 通用下发确认底座**：把“圈选壳子”彻底做薄。分段生产工厂看到的是「工单工序流水线截断页」（点一下某道工序即可落下一把剪刀，标明“本次下发至第 3 道”）；工段自治工厂看到的是带负荷条的「机器组看板」；日清工厂看到的是极简「日计划条」。所有页面底层共用同一个 `CommonDispatchModal` 预览与提交抽屉。
   - **取舍**：单厂视觉最贴身、噪音最少；但随着工厂形态增多，前端需要长期维护多套异构页面路由与交互状态。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 3（方案 B）：</strong>工厂专属定制轻页面（切换三类工厂查看不同壳子 + 统一 Scope 抽屉）</span>
    <a href="/demos/work-order-segmented-dispatch/dispatch-plan-b-custom-pages-03.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dispatch-plan-b-custom-pages-03.html" title="方案 B：工厂专属定制下发页" loading="lazy" style="width:100%;height:clamp(540px,72vh,760px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

3. **方案 C · 工单 × 工位组二维透视矩阵**：横向放工位组、纵向放生产工单，顶部挂日期窗过滤。点行头选中整张工单，点列头选中整个机器组，点单个单元格精准选中某工单的某道工序，一屏同时覆盖交叉切片。
   - **取舍**：适合工位组数量在 5~8 个以内且经常做自由交叉筛选的计划员；一旦工位组超过 10 个或不同产品工艺路径差异很大，矩阵会迅速变得稀疏且被迫横向滚动。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 4（方案 C）：</strong>工单 × 工位组二维透视矩阵（可点行头、列头、单元格交叉切片）</span>
    <a href="/demos/work-order-segmented-dispatch/dispatch-plan-c-matrix-pivot-04.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dispatch-plan-c-matrix-pivot-04.html" title="方案 C：工单与工位组二维透视矩阵" loading="lazy" style="width:100%;height:clamp(500px,68vh,700px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

三套原型对比完毕后，讨论没有立刻停在 UI 选型上，而是被一个真实的铸造业务场景直接拉回了领域建模的深水区。

---

## 2. 第一次思维转折：BOM 套子 BOM，还是单 BOM 分工序下发？

紧接着抛出的真实需求来自某消失模铸造工厂：

- **前段工序（「白模成型 → 粘涂烘干」）**：产能近似无限，只要拿到交期，就可以直接按交期倒排生产；
- **中段工序（「熔炼浇注」）**：产能严格受限，且必须按合金材质（如 `QT450`）与中频炉容积合批凑炉，无法直接按单张订单交期倒排。

此时出现了一个非常真实的纠结点：另一类铸造客户已经在系统里落了**「BOM 套子 BOM」**（例如把通用砂模建成子 BOM，单独提前预产 500 个入库备货，与最终铸件成品没有 1:1 比例绑定）。那在这家消失模工厂里，能不能也把「白模 + 粘涂」拆成一套子 BOM，主 BOM 只管「浇注 + 清理打磨」？

这个问题一旦把两个现场并排对比，分界线其实非常锋利：**这里的白模与最终浇注铸件永远保持严格的 1:1 绑定关系——生产一个定制白模，最终只对应浇注一件同订单成品，既不通用备库，也不会拆卖给别的订单。**

制造系统建模里有一条不能模糊的硬边界：

- **BOM 套子 BOM 解决的是「物料与库存解耦」**：子件是通用半成品，可脱离具体销售订单预产入库、多单领用、按安全库存补货、独立核算成本，与父成品**非 1:1 绑定**；
- **排程与下发分段解决的是「生产节奏解耦」**：前后道永远 **1:1 绑定同一张工单**，前道完工刷完涂料晾干后直接原地等待装箱浇注，不进出仓库做通用备库，唯一的差异只是**前后道排程与下发节奏不同**。

如果为了解决“前段无限产能倒排、中段有限产能凑炉”的排程差异，强行用「子 BOM」去切开一条 1:1 工艺，系统会立刻背上四个沉重的工程后遗症：

1. **物料与 BOM 主数据直接翻倍**：车间有 500 个铸件产品，就必须凭空多建 500 个“XX 白模半成品物料编码”和 500 套“白模子 BOM”，工艺变更时双倍维护。
2. **订单进度被物理割裂**：原本 1 张销售订单对应 1 张生产工单，拆成子 BOM 后变成「白模子工单 + 浇注父工单」两张独立单据，计划员查齐套和交期进度必须跨单拼接。
3. **改量、取消、换版成为对账噩梦**：客户临时把 50 件改成 40 件、或者改交期/升 BOM 版本，父子两张工单要靠复杂的跨单同步规则强行维持 1:1 数量守恒，任何一端已报工或已部分领料都会迅速导致错账。
4. **现场被迫多做“假入库 / 假领料”**：白模烘干后就在车间缓冲架上等装箱，根本不进半成品仓。拆成子 BOM 后，要么逼着工人每次多扫一道“虚拟入库 + 虚拟领料”，要么给系统打满“虚拟半成品跳过入库”的特例补丁。

因此第一次关键决策非常明确：**坚决不为了排程节奏差异去污染 BOM 结构，1:1 场景必须坚持「单 BOM + 分段预排与下发」**；只有真正具备通用备库属性的非 1:1 砂芯/毛坯，才走正宗的「BOM 套子 BOM」。

在否掉方案 1（子 BOM）后，我们对比了方案 2（单 BOM 纯手工选工序下发）和方案 3（单 BOM + 排程策略分段：白模/粘涂按「交期 − 缓冲期」倒排，浇注进凑炉池合批，后道随炉顺排），并做了一个两张同材质 `QT450` 工单的甘特沙盘，验证不同凑炉日期（`D5` 提前凑炉触发前道未齐、`D6` 正常凑炉全通过、`D7` 延迟凑炉触发超交期）下的约束校验逻辑：

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 5：</strong>BOM 套子 BOM vs 单 BOM 分段下发对照 + QT450 凑炉日期约束沙盘（点击 D5/D6/D7 试调）</span>
    <a href="/demos/work-order-segmented-dispatch/bom-vs-stage-dispatch-decision-05.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/bom-vs-stage-dispatch-decision-05.html" title="BOM套子BOM与分段下发决策对照" loading="lazy" style="width:100%;height:clamp(620px,78vh,860px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

到这里，单 BOM 方向已经彻底立住。但方案 3 刚一提出「白模倒排 + 浇注凑炉 + 后道顺排」，立刻迎来了第二次尖锐拷问。

---

## 3. 第二次思维转折：如果不同工厂的瓶颈不在浇注怎么办？

压力测试直接切中泛化性要害：

> “这套分段是不是相当于把造型/白模和浇注人为写死成了一个固定切分点？如果 A 厂瓶颈是浇注，B 厂瓶颈是制模，C 厂瓶颈是抛丸，D 厂是热处理和打磨双瓶颈，换一家客户岂不是立刻失效？”

确实，任何在代码里写死工序名称或固定前两道切一刀的设计，本质上都是在给单一客户做一次性定制。

为了验证泛化能力，这一轮推演引入了 TOC（约束理论）中「鼓-缓冲-绳」的抽象思路，把硬编码切点替换成**资源属性驱动的动态切分**：

- 不在几百套产品 BOM 里逐个配置分段，而是在**工位组**这一资源维度标记两类状态：
  - 默认：`非瓶颈 / 自动排程`（视为无限产能，按交期倒排或随前道顺排）；
  - 可选：`瓶颈 / 人工编排`（有限产能 / 合批凑炉 / 装炉）。
- 当系统遍历任意一张工单的工艺链时，**遇到标记为瓶颈的节点就自动切出一个断点**，零硬编码适配全部工厂拓扑：
  - **E 厂（0 瓶颈）**：无断点，自动退化为「整单按交期一键倒排下发」；
  - **A 厂（浇注在中间）**：`[白模 → 粘涂]` 前段倒排 ｜ `🔥 浇注` 凑炉池 ｜ `[抛丸 → 热处理 → 打磨]` 后段顺排；
  - **B 厂（制模在最前）**：`🔥 制模` 先排 ｜ 其余全流程随制模日期自动顺排；
  - **C 厂（抛丸靠后）**：`[白模 → 粘涂 → 浇注]` 先倒排 ｜ `🔥 抛丸` 瓶颈池 ｜ `[热处理 → 打磨]` 顺排；
  - **D 厂（热处理 + 打磨双瓶颈）**：自动切出多段与中间衔接段。

```text
computeSegments(routeOps, bottleneckSet):
  segments = [], buffer = [], seenBottleneck = false
  for op in routeOps:
    if op in bottleneckSet:
      if buffer not empty:
        segments.push(AutoSegment(position = seenBottleneck ? "between" : "before", ops = buffer))
        buffer = []
      segments.push(BottleneckSegment(op))
      seenBottleneck = true
    else:
      buffer.push(op)
  if buffer not empty:
    segments.push(AutoSegment(position = seenBottleneck ? "after" : "all", ops = buffer))
  return segments
```

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 6：</strong>工位组瓶颈属性驱动的动态分段推演（可切换 A~E 五厂预设或直接点击任意节点）</span>
    <a href="/demos/work-order-segmented-dispatch/dynamic-bottleneck-segments-06.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dynamic-bottleneck-segments-06.html" title="配置驱动的动态分段模型" loading="lazy" style="width:100%;height:clamp(540px,72vh,760px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

表面上看，这个模型已经足够优雅：配置落在工位组主数据上，全厂几百套 BOM 一次生效，任意位置、任意数量的瓶颈都能自动推导分段。然而，就在方案似乎已经完备的时刻，整场讨论中最具含金量的第三次质疑出现了。

---

## 4. 第三次思维转折：警惕「人工静态瓶颈」的长期架构债

这一轮的四个连环追问，直接把“动态分段模型”推到了未来 1~2 年的演进视角下审视：

1. 当前人工指定哪些机器组或工位组是“瓶颈”，本质上是不是为了当前手工排产阶段的**临时脚手架**？
2. 未来系统引入有限产能智能自动排产（APS）后，“瓶颈”会随订单结构、材质配比动态漂移（这个月大件多制模紧，下个月厚壁件多热处理紧），必然由算法实时计算识别，不再由人定义，对吗？
3. 今天引入“瓶颈工序”这个概念，是不是完全只为了解决当前分段预排与下发的需求？
4. 如果今天在核心主表里种下了 `isBottleneck` 字段，未来上线 APS 之后，**这套“手工制造瓶颈”的机制该如何干净地隐退？**

这四个问题直接戳破了刚才那个优雅方案里的隐蔽陷阱：**把一个运行态动态事实（哪台设备当前是瓶颈），错建成了领域模型里的静态主数据（`machine_group.is_bottleneck = true`）**。一旦把这个概念写进资源表、写进分段算法、写进前端文案，将来接入有限产能 APS 时，系统里就会同时存在“算法算出来的真瓶颈”和“人手工勾出来的假瓶颈”，业务语义互相打架，想删又牵扯历史配置和旧页面。

解开这个死结的办法，是**严格切分「永久资产」与「过渡期脚手架」**，从第一天起就不在核心领域模型里引入 `isBottleneck`：

### 1. 什么是永久资产（未来上线 APS 也永远不会退场）？

**「单 BOM + 任意范围分段预排与下发」（`ScopedScheduleDispatch`）是永久资产。** 原因很简单：哪怕未来 APS 已经具备了完整工时定额、设备日历与炉容约束，一键把未来两周的全流程任务全部算完，APS 产出的依然是**预排草稿**。车间现场绝不会在周一早上把两周后的清理、打磨、机加任务一次性推送到工位终端。计划员依然需要按日期、按工位组、按工单工序分段，把未来 1~2 天要干的草稿转成正式工位任务。因此分段下发本身不是过渡方案，而是制造执行的长期底座。

### 2. 过渡期脚手架怎么设计才能零债务退场？

为了不污染核心主数据，对比了两种完全不出现“瓶颈”一词的隔离写法：

| 隔离做法 | 当前阶段形态 | 未来接入有限产能 APS 后的演进 / 退场方式 | 对核心领域模型侵入 |
| :--- | :--- | :--- | :--- |
| **做法 A（最轻 · 零领域债，最终采纳）**<br>仅新增「常用下发组 / 常用工位组（快捷勾选组合 Preset）」 | 工厂按自己习惯保存 2~3 个快捷筛选组合（如：`白模+粘涂`、`浇注及后续全部`），在预排和下发入口点击即可自动勾选对应工序 | 它本质只是查询/操作层的**快捷筛选收藏夹**；APS 上线后可直接保留作快捷下发过滤组，或随时停用删除，**零重构成本** | **0 侵入**（不改工位组与 BOM 主表语义） |
| **做法 B（平滑演进备选）**<br>字段不叫 `isBottleneck`，而叫「排程接入方式 `schedulingMode`」 | 当前仅 2 个枚举：`AUTO_BACKWARD`（无限产能倒排）、`MANUAL`（跳过倒排、人工凑炉） | APS 上线后自然扩展第 3 个枚举 `APS_FINITE`（交给智能排产引擎）；工厂切换后原有 `MANUAL` 自动隐退，动态瓶颈由 APS 实时计算展示 | 低（仅排程策略枚举扩展） |

最终团队果断选择了最轻、最干净的**做法 A**，并叠加前面交互原型对比中维护成本最低的**方案 A（统一工作台）**：

- **不建“人工瓶颈”主数据**，彻底把“瓶颈识别”留给未来的 APS；
- **新增轻量的常用快捷分组配置**（工位组映射工序），在「预排程」与「下发任务」两个入口统一消费；
- 回到这家消失模铸造厂的日常操作，高频动作收敛到极简的**两次点击**：
  1. **点击 1**：预排 / 下发「白模 + 粘涂」；
  2. **点击 2**：预排 / 下发「浇注及后续全部工序」。

---

## 5. 最终落地形态与四重防漏排护栏

收敛到“做法 A + 方案 A 两次点击”后，现场落地前还必须过最后一关——**防御性拷问**：

> “如果计划员平时只点快捷按钮排「白模 + 粘涂」，会不会漏考虑其他工位？怎么从系统机制上规避或直接拒绝这类漏排/漏发？”

答案很明确：如果前端只是机械执行 `WHERE machine_group_id IN ('白模组', '粘涂组')`，确实会暴露出 **4 类隐蔽且致命的漏排风险**。因此方案 A 的最终落地版，把以下**四重防漏护栏**直接内嵌进了快捷组与后端统一校验链路中：

| 潜在遗漏场景 | 真实制造现场为什么会漏 | 规避 / 硬拒绝护栏 |
| :--- | :--- | :--- |
| **1. 前道或中间夹杂其他工位**<br>（最危险 · 跳步断层） | ① 误操作只勾「粘涂」漏了「白模」；<br>② 某特殊复杂件在 `白模 → 粘涂` 中间多插了一道 `修模烘干（修模组）`，而 `修模组` 不在快捷组名单里 | **护栏 1：前道闭包自动补全 + 422 强拦截**<br>复现并前端化现有 `TaskCascade` / `validateScopedCoverage` 逻辑：命中某工序时沿工艺树向上遍历全部未完成前道，默认自动连带勾选并标橙色 `⚠ 依赖自动带出（不在本组）`；若人工强行取消前道，前端置红禁灰确认按钮，后端同步返回 `422` 硬拒绝，绝不允许跳步 |
| **2. 后段“漏尾” / 新工位组忘加进组**<br>（最隐蔽 · 漏排尾道） | 半年后车间新添了 `热处理组` 或 `机加组` 并配进新 BOM，但没人记得去改第 2 个常用组名单；计划员点完两组以为全排完了，尾道被静默遗漏 | **护栏 2：第 2 组采用「剩余全部工序」补集兜底语义**<br>快捷分组支持两种类型：`EXPLICIT_GROUPS`（指定工位组集合）与 `REMAINING_ALL`（剩余全部未排/未发工序补集）。「浇注及后续全部」不死绑静态名单，无论未来新增多少后道工位组，一键从数学补集上 100% 兜底扫清 |
| **3. 并行支线漏排**<br>（多分支汇合 · 缺件卡壳） | 某带芯叶轮工单存在并行支线 `制芯（制芯组）`，与 `白模 → 粘涂` 共同作为 `浇注` 的前道；点第 1 组时 `制芯` 不在粘涂的前道链上，容易被忘掉直到浇注前才发现缺芯 | **护栏 3：并行支线显式提醒 + 汇合点硬兜底**<br>在点选第 1 组时，扫描命中工单是否存在尚未覆盖的并行前道支线，在工单卡片顶部给出蓝色提示条与 `+ 顺带勾选` 快捷按钮；即使阶段 1 暂未勾选，到了阶段 2 勾选 `浇注` 时，护栏 1 的前道闭包也会把 `制芯` 强制拉出，绝不缺芯浇注 |
| **4. 视觉盲区与同工位组跨工序复用**<br>（全局失察 / 误勾后道） | ① 计划员不知道厂里还有工位组从未归入自定义快捷组；<br>② 某工位组既做前道修整又做后道打磨，只按工位组名筛选会误把后道一起勾进来 | **护栏 4：覆盖率体检 + 进度分母 + 组内可选限定工序**<br>① 顶部常驻覆盖率体检提示未归组工位组；<br>② 每张工单卡片显式展示 `已完 X · 本次 Y / 共 N 道` 进度分母，右侧显示整批剩余未处理道数；<br>③ 快捷组默认按工位组映射工序，同时支持组内可选限定工序及工单条上单道工序手工微调 |

数据结构上，这套设计对原有核心表几乎零侵入——只增加一张轻量的快捷分组配置表，同时为 `ScopedScheduleDispatch` 和预排入口 `saveTaskSchedule` 复用同一套过滤与前道闭包校验规则：

```text
DispatchPresetGroup {
  id:           SnowflakeId
  factoryId:    Long
  name:         String          // 如 "白模 + 粘涂" / "浇注及后续全部"
  mode:         EXPLICIT_GROUPS | REMAINING_ALL
  groupRules: [                 // 仅 EXPLICIT_GROUPS 时生效
    { machineGroupId: Long, optionalProcessIds?: Long[] }
  ]
  sortOrder:    Int
}
```

下面这套最终细化版原型放进了 3 张极具代表性的测试工单——标准 5 道工艺件（`WO-1205-01`）、中间夹杂非本组 `修模烘干` 且尾部新增 `热处理` 的复杂件（`WO-1205-02`）、以及带并行支线 `制芯` 汇入 `浇注` 的带芯叶轮（`WO-1205-03`）。可以直接在顶部切换 **「① 预排程模式 / ② 下发任务模式」**，并依次点击三个快捷按钮，完整体验自动补全、补集兜底、并行提醒与漏前道硬拦截的效果：

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 7（最终收口版）：</strong>做法 A + 方案 A 双步快捷预排/下发与四重防漏护栏（可点击测试误操作拦截）</span>
    <a href="/demos/work-order-segmented-dispatch/dispatch-plan-a-presets-07.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/work-order-segmented-dispatch/dispatch-plan-a-presets-07.html" title="方案 A 细化版：双步快捷预排下发与四重防漏护栏" loading="lazy" style="width:100%;height:clamp(600px,78vh,860px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

---

## 6. 四次思维演进总览与待拍板工程边界

把整场讨论的起承转合拉成一张表，可以很直观地看到方案是如何一步步做减法、把复杂度从核心领域模型剥离出去的：

| 演进阶段 | 初始设想 / 触发问题 | 暴露的深层矛盾 | 关键思维转换与收敛结果 | 沉淀资产 vs 舍弃包袱 |
| :--- | :--- | :--- | :--- | :--- |
| **阶段 1：多维聚合定调** | 新增按工序、按机器组下发，担心不同工厂页面把后端写乱 | 按工序名跨单聚合易受改名/循环工序干扰；按组发不加日期窗易过载 | **前端可按厂定制聚合壳子，后端坚守单一 `DispatchScope` 流水线**；优先落地「工单选工序」与「工位组 + 日期窗」 | **沉淀**：统一 `ScopedScheduleDispatch` 契约与三套视觉原型参照 |
| **阶段 2：BOM 边界辨析** | 消失模白模倒排、浇注凑炉，纠结是否借用“BOM 套子 BOM” | 1:1 工艺硬拆子 BOM 会导致主数据翻倍、工单割裂、改单错账、假入库领料 | 划清 **BOM（物料/库存解耦，非 1:1 备库）** 与 **分段下发（生产节奏解耦，1:1 绑定）** 的职责边界 | **沉淀**：单 BOM 路线彻底锁死<br>**舍弃**：用子 BOM 解 1:1 排程 |
| **阶段 3：泛化性压测** | 按白模/浇注切段，被质疑“换厂瓶颈在制模/抛丸/热处理怎么办” | 写死工序名或固定前 N 道无法跨厂泛化 | 改由资源维度动态切分断点，0 瓶颈自动退化整单倒排，多瓶颈自适应切段 | **验证**：明确了任意位置分段推演逻辑与例外手工覆盖原则 |
| **阶段 4：去债务收口** | 追问“人工指定瓶颈是不是临时脚手架？未来上 APS 怎么隐退？” | 把动态运行态瓶颈错建成静态主数据 `isBottleneck`，会与未来 APS 语义打架 | 严格隔离**永久底座（分段下发）**与**零债脚手架（常用快捷分组 Preset）**，配齐四重防漏护栏 | **沉淀**：做法 A + 方案 A 统一工作台<br>**舍弃**：核心表 `isBottleneck` 字段 |

### 维护成本与开发前待敲定的两个轻量边界

整体落地的维护成本集中在两处：一是后端 `ScopedScheduleDispatch` 需要把 `DispatchScope` 扩展到 `partIds`、`machineGroupIds` 与 `dateRange`，并把前道闭包校验同步复用至预排入口；二是前端方案 A 工作台需要在单张工单卡片上实时计算前道依赖闭包、并行支线提示和进度分母。由于没有修改 BOM 结构，也没有往工位组主表塞入排程/瓶颈语义，对既有单工单主链路和未来 APS 接入几乎没有历史负担。

在拆解具体接口与数据库迁移脚本前，还有两个产品交互口径待最终拍板：

1. **配置复用粒度**：「常用工位组（预排用）」与「常用下发组（下发用）」默认建议共用同一份 `DispatchPresetGroup` 配置，避免工厂维护两套一模一样的分组名单；仅当确认存在同一工厂“预排切法”与“下发切法”长期不同的场景时，再增加 `usageScope` 区分。
2. **命中中间非本组前道时的默认动作**：例如点击「白模 + 粘涂」时遇到中间夹杂 `修模烘干（修模组）` 的特殊工单，默认采取**自动连带勾选并橙色高亮提示**（操作流畅、不打断批处理），还是采取**直接阻断报错、强制用户先补勾或改组配置**，可根据目标车间的防呆严格度二选一。
