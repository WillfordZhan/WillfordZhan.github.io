---
title: "制造执行系统支持 BOM 嵌套子 BOM：三方案演进、拓扑合单与末端 BatchJob 分配设计"
date: 2026-12-04 21:12:37
categories:
  - "制造系统"
  - "APS设计"
tags:
  - "APS"
  - "MES"
  - "BOM"
  - "BatchJob"
  - "架构设计"
source_archive:
  id: 20261204-sub-bom-nested-consolidated-batch-job
  rel_path: source_materials/posts/20261204-sub-bom-nested-consolidated-batch-job
  conversation_file: conversation.jsonl
---

铸造车间里，砂壳和砂芯有一类典型通用件：它们本身具备完整工艺（如混砂 → 射芯 → 固化涂敷），既需要单独下达备库工单并跟踪库存，又会被泵体、阀体、阀盖等多个父产品 BOM 嵌套引用。

当多张父工单同时用到同一款通用砂芯时，如果按父工单各自展开派工，后台任务数和工人报工操作量会按引用次数成倍放大。本文记录这次围绕“BOM 嵌套子 BOM + 跨工单合并派工报工”的架构调研、三方案取舍以及最终定稿的后端设计，文内附有可直接在浏览器里操作的交互原型。

## 1. 原系统的四处结构性阻力

在拆解现状代码与表结构后，发现原有制造引擎主要卡在四个单工单假设上：

1. **BOM 仅支持单根独立树**：`ManufacturingTree<BomPart>` 要求唯一的 `FINISHED_PRODUCT` 根节点，`RAW_MATERIAL` 不允许挂子节点或工序，数据库缺少 `sub_bom_id` 引用列和跨 BOM 防环检测。
2. **跨工单合并卡锁死了父产品**：`ScheduleCards.mergeKeys()` 按 `[productId, bomId, bomVersionNo, sourceBomRevision, processId, operation]` 分组。不同成品引用同一个砂芯时无法合卡，且底层 `ScopedScheduleDispatch` 依然逐单生成独立 `mfg_jobs`。
3. **前道供给与耗用台账局限于同工单内**：`ExecutionProgress.predecessorInputs(part)` 只读取同工单树内子节点；`MaterialLedger.captureReport()` 强制校验 `source.productOrderId == part.productOrderId`，阻断共享子工单向多个父工单跨单供料。
4. **工位联合报工不支持按优先级自动分摊**：`JointReports` 仅支持工人手工给每一行任务逐条填数，没有 `BatchJob` 汇总大卡与优先级预分配机制。

同时，现状也有几块可直接复用的底座：`mfg_sales_orders.priority`（`urgent` / `high` / `normal` / `low`）已存在；`mfg_product_orders` 已支持 `source_sales_item_id` 可空与 `source_type` 字段；`ProductStockInCommands` 已支持末道已审报工转入库；`BomPush` 确立了“快照冻结 + 选择性下推”的版本治理模式；全模块数值统一使用 `10^8` 定点整数与 `Ratio` 精确换算。

## 2. 业务边界与三方案演进取舍

在进入具体建模前，先对齐了两条业务口径：

- **双标签身份**：子 BOM 保留 `FINISHED_PRODUCT`（成品）标签，可随时独立下单生产并入库；同时在 `mfg_boms` 加打 `is_common_semi = 1`（通用半成品）标签，允许被父 BOM 嵌套。
- **本期暂不做半成品仓 ATP/MRP 预分配**：下发合并阶段暂不自动扣减半成品仓库存，先按上游需求之和直接合并；只在合并汇总层预留未来扣减可用库存的扩展位。

围绕“多工单共享子 BOM 到底在哪个粒度合并、谁来分配产出”，方案经历了三轮收敛：

| 维度 | 方案一：`BatchJob` 合并壳 + 前端预分配 | 方案二：全过程物理共享子工单 + 后端供给池 | 方案三（定稿）：过程共享不分配 + 末端 `BATCH_JOB` |
| :--- | :--- | :--- | :--- |
| 后台任务量（`N` 父单 × `M` 工序） | 仍为 `N × M` 条 `Job` | 压缩为 `M` 条共享 `Job` | 压缩为 `M` 条共享 `Job` |
| 中间工序处理 | 需对每道中间工序做前端分配 | 全过程都由供给池分配 | **只建 1 套共享任务，完全不分配** |
| 多工序前道互卡风险 | 高（前道分给 A，后道分给 B 会被拦截） | 中（需深改前道供给与耗用边界） | **无（过程在子工单内线性推进）** |
| 多层嵌套复杂度 | 归属与配比组合爆炸 | 跨层分配状态难解耦 | **单级交付（L2 → L1 → L0）** |
| 工位单引用体验 | 需判断是否建壳 | 统一走供给台账 | **`K <= 1` 自动退化为普通 `JOB` 卡** |

**为什么放弃方案一，收敛到方案三**：
方案一用 `BatchJob` 外壳聚合同工序 `Job`，虽然对单工单内核改动最小，但一旦子 BOM 包含 3~5 道连续工序（混砂 → 射芯 → 修芯 → 涂敷 → 烘干），如果把混砂分给工单 A 100 件、分给工单 B 0 件，到烘干工序想分给 B 30 件时就会触发 `ExecutionProgress.reportableFor(jobId)` 拦截。到了多层嵌套（父 BOM → 子 BOM-1 → 子 BOM-2）时，中间工序分摊更是会彻底失控。

方案三把分配边界严格收敛在**每个子 BOM 的第 `M` 道末端成品节点**：前 `M - 1` 道过程工序物理共享 1 套 `ProductPart + Job`，照常独立报工、领料、计件和记报废，完全不参与父工单分配；只有末端节点在直接上游引用数 `K >= 2` 时，才在工位端投影为 `BATCH_JOB` 大卡，由前端按优先级预分配并随报工原子落账。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 1：</strong>业务逻辑沙盘（优先级瀑布分配 / 防抢占下限）与三方案对比</span>
    <a href="/demos/sub-bom-nested-batch-job/sub-bom-logic-architecture.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/sub-bom-nested-batch-job/sub-bom-logic-architecture.html" title="业务逻辑沙盘与三方案对比" loading="lazy" style="width:100%;height:clamp(580px,75vh,820px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

## 3. 增量数据模型与防环校验

由于主干已经合入独立工单能力，`mfg_product_orders` 本期不需要改表结构，直接在业务层新增 `source_type = 'SUB_BOM_SHARED'` 即可。增量变更集中在两部分：

1. **既有表加列**：
   - `mfg_boms` 增加 `is_common_semi tinyint(1) NOT NULL DEFAULT 0`；
   - `mfg_bom_parts`、`mfg_sales_parts`、`mfg_product_parts` 增加 `sub_bom_id`、`sub_bom_version_no`、`sub_bom_revision`、`sub_bom_expand_mode`（`SHARED_END_BATCH` / `NONE`）。
2. **新增 2 张关系表**（严格沿用雪花 ID 与 `10^8` 定点整数）：
   - `mfg_sub_order_links`：记录共享子工单 `sub_order_id` 与直接上游供给锚点 `(upstream_order_id, upstream_part_id)` 的绑定关系，维护 `demand_amount`、`delivered_amount`、`pending_delivered_amount`，以及从上游继承来的 `effective_priority`、`effective_due_date` 和 `link_seq`。
   - `mfg_sub_report_allocations`：记录末道单次 `mfg_reports` 对各条 `link_id` 的合格交付分配明细 `allocated_amount`、分配来源（`AUTO_PRIORITY` / `MANUAL_ADJUSTED` / `SINGLE_AUTO`）与审核状态（`pending` / `approved` / `cancelled`）。

在保存 BOM 时同步校验两点：一是挂载了 `sub_bom_id` 的节点其 `material_id` 必须与目标子 BOM 一致，且该节点在父 BOM 中不能再挂子节点或工艺步骤（它只作为供给锚点存在）；二是执行跨 BOM 的 DFS 防环检测，嵌套深度上限 5 层，成环直接返回 `422 SUB_BOM_CYCLE_DETECTED`。

## 4. 多层嵌套的 DAG 拓扑合单算法

多层嵌套下发时，**不能按简单 BFS 逐层展开**，必须先构建涉及子 BOM 的引用 DAG，按入度拓扑排序（Kahn 算法）从浅层向深层归集。

以一个 3 层铸造场景为例：
- 顶层勾选下发 3 张成品工单：`WO-A`（泵体，`urgent`，12-05，需 `SUB1` 100 套）、`WO-B`（阀体，`normal`，12-08，需 `SUB1` 60 套）、`WO-D`（阀盖，`high`，12-06，直接需 `SUB2` 80 个）。
- 中层子 BOM `SUB1`（砂芯组件）包含「组合装芯」（配比 `SUB2 = 2:1`）和「整体涂敷烘干」。
- 底层子 BOM `SUB2`（通用小砂芯）包含「混砂 → 射芯 → 固化质检」。

如果用普通 BFS，`WO-D` 在第 1 层直接引用 `SUB2` 会先触发一次下发，等 `SUB1` 展开到第 2 层时又会产生一次 `SUB2` 需求，导致同一款 `SUB2` 被拆成两张子工单。按入度拓扑序先处理入度为 0 的 `SUB1`，就能把 `SUB1` 产生的 `160 × 2 = 320` 个 `SUB2` 需求与 `WO-D` 的 `80` 个需求精准汇合，最终 `SUB2` 只生成 **1 张**需求为 `400` 的共享子工单：

```text
releaseConsolidated(selectedDemands):
  topOrders = createTopLevelOrdersWithoutSubExpansion(selectedDemands)
  pendingAnchors = collectSubBomAnchors(topOrders) // [(WO-A.SUB1=100), (WO-B.SUB1=60), (WO-D.SUB2=80)]

  topoQueue = topologicalSortSubBoms(pendingAnchors)
  while subMergeKey = popNextZeroInDegree(topoQueue):
    linksForThisSub = pendingAnchors.removeAll(subMergeKey)
    totalDemand = sum(link.demandAmount for link in linksForThisSub)
    effPriority = minRank(link.effectivePriority for link in linksForThisSub)
    effDueDate  = minDate(link.effectiveDueDate for link in linksForThisSub)

    // 未来 ATP/MRP 扩展点：在此处扣减半成品仓可用库存后再生成净缺口子工单
    subOrder = createSubBomProductOrder(subMergeKey, totalDemand, effPriority, effDueDate)
    createSubOrderLinks(subOrder, linksForThisSub)
    dispatchSingleSetOfJobs(subOrder) // 前 M-1 道过程各 1 Job，第 M 道末端 1 Job

    childAnchors = collectSubBomAnchors([subOrder], effPriority, effDueDate)
    pendingAnchors.addAll(childAnchors) // WO-SUB1 推入 SUB2=320，与 WO-D.SUB2=80 合并为 400
```

同时，**多层严格单级交付**：`L2` 末道只把产出分配给 `L1`（`WO-SUB1`）和直连的 `L0`（`WO-D`），不穿透直分给 `WO-A/WO-B`；`L1` 过程工序「组合装芯」的可报数量按 `floor(收到 SUB2 交付量 / 2)` 实时解锁，待 `L1` 末道完成后再向 `WO-A/WO-B` 分配。

## 5. 工位 `BATCH_JOB` 投影与前端优先级预分配

在 `GET /manufacturing/api/station/job-cards` 投影层，沿用与现有 `type = "LOOP_GROUP"` 平行的扩展方式：

- **过程工序（如混砂、射芯、装芯）**：返回普通 `type = "JOB"`，与现有工位卡零差异。
- **末端节点且 `K <= 1`**：自动退化为普通 `type = "JOB"`，提交报工时如果只有一个上游 link，后端自动把合格数记入该唯一 link，工人零额外操作。
- **末端节点且 `K >= 2`**：投影为 `type = "BATCH_JOB"` 大卡，附带 `batch.links[]`（每条直接上游的优先级、交期、需求量、已交付量与 `remainingDeliverable`）。

工人在工位填写本次合格数量 `produced` 与报废数量 `scrapped` 后，前端按 `effectivePriority → effectiveDueDate → linkSeq` 瀑布式算出每条直接上游的预分配量（受各行 `remainingDeliverable` 限制），允许人工微调并校平总和 `∑subDeliveries.amount == produced`。

报废数 `scrapped` 完整留在共享子工单本身，不拆给父工单。后端收到提交后在单事务内插入 1 条 `mfg_reports` 和 `K` 条 `mfg_sub_report_allocations`；审核通过后增加各 `link.delivered_amount`，直接上游工单的前道可用量 `ExecutionProgress.producedOf(upstreamAnchorPart)` 即时生效。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 2：</strong>BatchJob 合并大卡、前端优先级预分配与前道受限顺延</span>
    <a href="/demos/sub-bom-nested-batch-job/sub-bom-batch-job-prototype.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/sub-bom-nested-batch-job/sub-bom-batch-job-prototype.html" title="BatchJob 合并大卡与前端优先级预分配" loading="lazy" style="width:100%;height:clamp(580px,75vh,820px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

## 6. 过程独立统计与已审更正撤回防线

### 四维统计口径

过程工序物理共享后，各维度的账目口径如下：

1. **工位计件与工序实绩**：直接汇总共享子工单下各工序的 `mfg_jobs` 与 `mfg_reports`，100% 精确，无重复计算。
2. **原辅料耗用**：硅砂、树脂等耗用挂在共享子工单对应投入工序，沿用原有 `MaterialLedger` 落账，反映真实批次耗料。
3. **父工单进度**：供给锚点读取 `mfg_sub_order_links.delivered_amount` 作为真实已交付量，同时通过 `subOrderRef` 透视子工单当前过程工序的共享在制进度，避免造假拆分。
4. **成本核算**：支持按分步法从 `L2 → L1 → L0` 逐级结转。

### 已审更正 / 撤回的 409 下限保护与锁序

共享交付一旦被直接上游工单的后续工序消耗（或被待审核报工占用），子工单就不能任意下调或撤回这笔已审交付。对于受影响的直接上游工单 `U` 及锚点 `A`，已消耗下限为：

```text
upstreamConsumed(U, A) =
  sum_{S_k in succ(A)} (produced(S_k) + scrapped(S_k) + pendingGood(S_k) + pendingScrap(S_k)) * ratio(A / S_k)
```

在已审更正或整体撤回（`cancelReport`）时，每条被调减的 `link` 都必须满足：

```text
newDelivered = delivered_amount - oldAlloc + newAlloc >= upstreamConsumed(U, A)
```

突破下限则事务回滚并返回 `409 Conflict`（错误码 `SUB_DELIVERY_CONSUMED`），提示上游已消耗数量和允许调减的最小值。

为防止跨子工单与多个父工单并发操作产生死锁，所有涉及跨单更新的写事务（末道审核、已审更正、已审撤回、父单提前结束释放需求）统一按固定顺序在 `SELECT ... FOR UPDATE` 中获取行锁：

1. 先锁共享子工单 `mfg_product_orders.id = subOrderId`；
2. 按 `upstream_order_id ASC` 升序锁定全部关联的直接上游工单；
3. 按 `link.id ASC` 升序锁定 `mfg_sub_order_links`；
4. 最后按 `job.id ASC` 锁定涉及的具体任务。

<div class="demo-embed" style="margin:1.25rem 0;border:1px solid #e2e8f0;border-radius:10px;overflow:hidden;background:#f8fafc;">
  <div style="display:flex;justify-content:space-between;align-items:center;padding:8px 12px;background:#f1f5f9;border-bottom:1px solid #e2e8f0;font-size:13px;">
    <span><strong>交互原型 3：</strong>方案三定稿（3 层嵌套拓扑合单、4 维统计看板与 409 防线）</span>
    <a href="/demos/sub-bom-nested-batch-job/sub-bom-scheme3-multilevel-prototype.html" target="_blank" rel="noopener">新窗口全屏打开 ↗</a>
  </div>
  <iframe src="/demos/sub-bom-nested-batch-job/sub-bom-scheme3-multilevel-prototype.html" title="方案三定稿：3层嵌套与409防线" loading="lazy" style="width:100%;height:clamp(580px,75vh,820px);border:0;display:block;background:#f8fafc;"></iframe>
</div>

## 7. 代价与待拍板工程边界

这套方案把多工单共享的复杂度压在了末端节点和 2 张关系表上，普通无子 BOM 工单以及仅单次引用的子 BOM 几乎没有额外负担。对应的维护成本在于：需要在核心执行链路中维护跨工单的固定锁序，并在 `ExecutionProgress` 中把 `sub_bom_id != null` 的供给锚点接入 `mfg_sub_order_links` 口径。

还有一个在 V1 上线前需要明确取舍的边界：当末端 `BATCH_JOB` 实际合格产出超出全部直接上游链接剩余需求之和（即末端超产）时，是允许超产部分留作子工单余量直接复用 `ProductStockInCommands` 转半成品入库，还是在 V1 先把 `overreportAllowed` 严格拦截在 `∑linkRemaining` 之内。从数据结构看，两种选择都不影响主链路，按车间现行超报管控习惯二选一即可。
