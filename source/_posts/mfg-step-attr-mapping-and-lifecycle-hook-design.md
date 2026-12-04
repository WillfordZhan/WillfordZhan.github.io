---
title: "多租户制造系统工序属性映射与生命周期 Hook 架构设计：从三方案推演到固定三表动态矩阵"
date: 2026-12-05 03:54:42
categories:
  - "制造系统"
  - "架构设计"
tags:
  - "MES"
  - "多租户"
  - "BOM"
  - "Hook"
  - "自定义字段"
  - "数据库设计"
  - "架构设计"
source_archive:
  id: 20261205-mfg-step-attr-mapping-and-lifecycle-hook
  rel_path: source_materials/posts/20261205-mfg-step-attr-mapping-and-lifecycle-hook
  conversation_file: conversation.jsonl
---

多租户 SaaS 制造系统进入多家铸造厂后，热处理这类强工艺依赖的工序很快会撞上两个冲突：一是各家工厂的数据模型和计算口径完全不同——工厂 A 把材质记在产品自定义字段 `CF003`，按材质查表决定热处理标准工时（`standardTime`）、静置时间（`restMinutes`）和默认炉组；工厂 B 把材质记在 `CF001`，还要叠加单件重量分档，并且只有满足条件的产品才需要插入热处理工序；二是系统只有**一套云端通用代码**，不支持按客户拆分支或多实例部署，代码里既不能写 `if (tenant == A)`，也不能写死“热处理”“材质”这类业务硬编码。

围绕「工序自定义属性 Mapping」和「制造生命周期 Hook 机制」这两个诉求，这次架构设计经历了四次收敛：从对比字段直连、维度查表矩阵、规则公式引擎三套方案，到拍板**「固定三表 + 元数据 JSON 化」**解决“自定义行列是否要按客户分表”的核心顾虑，再厘清**「单套云端代码如何承接租户 Hook」**的三段位执行器与三段式事务红线，最终将一期落点收口在**「方案二动态矩阵 + 模板工艺生成/下推产品工艺的第一个生命周期 Hook」**。

---

## 1. 问题背景、现状底座与快照冻结边界

动手设计新表和扩展点之前，先盘点制造模块既有的业务链路和可复用底座。如果忽略既有快照边界，后续规则改写很容易误伤已排产的历史工单。

### 1.1 制造数据的“逐级快照冻结”链路

制造模块从工艺模板到现场任务，是一条严格的**逐级拍照冻结**流水线：

```text
[1] 模板 BOM 生成产品 BOM 套（TemplateGeneration.generate）
  POST /generateBomsFromTemplate -> ManufacturingDefinitionsService.generateBomsFromTemplate()
    -> ManufacturingWrites.commit()：先查幂等回执（命中则直接重放旧结果，不再跑业务）
    -> 预加载事实：跨库读取产品、物料主档基础字段
    -> TemplateGeneration.generateTarget()
       -> 校验模板修订号、目标 BOM 编号唯一性、物料绑定
       -> 遍历模板节点 -> instantiate()：复制模板节点的 extra_json、分配新雪花 ID
       -> BomDefinition.save()：执行树不变量校验（无环、单根、重算 rootRatio）
       -> 落库 mfg_boms / mfg_bom_parts / mfg_bom_part_extra + 写 mfg_events 审计日志与幂等回执

[2] 订单生成需求树（SalesItemApplicationService.capture）
  选定或刷新订单 BOM -> SalesPartTree.capture(bom)：把产品 BOM 完整拍成冻结快照
    -> 落库 mfg_sales_part_trees / mfg_sales_parts / mfg_sales_part_extra（后续改 BOM 不影响老订单）

[3] 下达工单（OrderRelease） & [4] 排程派工建任务（DispatchTasks）
  OrderRelease.release()  -> 从冻结的 SalesPartTree 展开为 ProductOrder + ProductPart（冻结 extra_json）
  DispatchTasks.dispatch() -> 按前道约束与工位日历生成 mfg_jobs（排程阶段消费 standardTime 与 restMinutes）
```

这条链路划出了一条必须守住的领域红线：**每一级只影响新生成或显式下推出来的下游快照，绝不能因为上游材质对照表改了一行，就去暗中篡改已经开工的历史工单。**

### 1.2 已有可复用底座与真实缺口

盘点代码库后发现，大部分基础设施已经存在，不需要从零造轮子：

1. **自定义字段目录已存在**：`CustomFieldService` 与 `custom_field_definition` 表已经按 `(tenant_id, table_name)` 管理产品主档（`product`）、配料/材质方案（`charge_recipe`）等表的固定字段和自定义字段（`CF001`~`CF999`）。前端配置映射源时可以直接拉取租户可见的字段目录，不用手工拼字段名。
2. **工序时间参数结构已规范化**：模板工序（`mfg_step_templates`）、模板 BOM 节点（`mfg_bom_template_parts`）、产品 BOM 扩展（`mfg_bom_part_extra`）、订单需求节点扩展（`mfg_sales_part_extra`）以及工单节点（`mfg_product_parts`）的 `extra_json.bomEditor` 中，都已经统一承载了 `StandardTime`（`{ mode, minutes }`）和 `OperationTiming`（`restMinutes`）结构，并有现成的合法性校验函数。
3. **多租户扩展路由已有范式**：既有的多租户定制框架 `CustomizationService` 已经跑通了「单套云端代码 + 按 `(tenant_id, extension_point)` 动态选择实现 + `CUSTOM_FIELD` 参数绑定」的模式。
4. **真正的缺口只有一个**：制造模块内部的产品只读投影对象 `Product` 目前只携带 `code`、`name`、`materialId`、`bomId` 等少量字段，还没有把产品表上的自定义字段集合（`customValues`，如材质、热处理规范）以及冷却静置类固定属性透传进制造域。

---

## 2. 工序自定义属性 Mapping：三方案推演与取舍

核心设计前提很明确：**代码里不出现“热处理”或“材质”字段硬编码**，所有映射关系都退化成“某模板工序的目标属性”与“宿主实体固定/自定义字段”之间的元数据绑定。沿着这个方向，我们先横向推演了三个方案。

### 方案一：声明式字段直连映射表

只建 1 张配置表 `mfg_step_attr_mapping`，直接声明「工序目标属性 ← 宿主实体字段 + 可选单位换算 + 兜底值」：

```text
热处理.bomEditor.restMinutes          <- product.coolingStandingHours (× 60)
热处理.bomEditor.standardTime.minutes <- product.CF008
```

- **优点**：模型最轻、实现最快、配置界面接近零学习成本，下拉框直接复用 `CustomFieldService` 字段列表。
- **硬伤**：**无法解决“按材质查多属性”**。铸造厂往往有 500~1000 个产品，但常用材质只有 10 来种。如果产品主档里只维护了“材质 = QT500-7”，工艺员不可能愿意在 1000 个产品上分别把热处理工时、静置时间、炉温和默认工位组各抄一遍。直连模式一旦遇到“多产品共享同一材质工艺规范”，维护成本会直接爆炸。

### 方案二：维度查表联动矩阵 + 字段绑定（一期主力）

把问题拆成两个正交层次，并且**天然向下兼容方案一**：

1. **绑定关系层（接线板）**：声明某模板工序使用 `DIRECT_FIELD`（直连，即方案一）还是 `LOOKUP_MATRIX`（矩阵查表）。若是查表模式，指定 1~N 个条件维度分别从哪个实体字段取值（例如 `dim1 ← product.CF003(材质)`、`dim2 ← product.singleWeight(单重)`）。
2. **查表矩阵层（规格对照表）**：租户自己维护一张类似 Excel 的对照矩阵，一次命中即可带出整组工序属性：

```text
(材质 = QT500-7, 规范 = 调质)
  -> standardTime: { mode: "fixed", minutes: 480 }
  -> restMinutes: 120
  -> defaultMachineGroupId: "热处理炉A组"
  -> parameters: [{ name: "工艺曲线", value: "880℃保温3h" }]
```

- **优点**：
  - 精准契合制造现场“少量材质/工艺规格覆盖大量产品”的分布特征，产品表只需维护材质本身；
  - 矩阵变更后，可复用制造模块现有的「模板工序显式预览下推」机制，由用户勾选目标产品 BOM 显式更新，严格遵守快照隔离；
  - 纯数据查表，行为 100% 确定，没有任何脚本注入或死循环风险。
- **局限**：无法直接表达连续非线性公式（例如 `minutes = 180 + ceil(singleWeight / 10) * 20`），但下文引入 `RANGE` 区间列后，已经可以覆盖绝大多数“按单重/壁厚分档”的实际场景。

### 方案三：声明式规则 / 公式引擎

维护一张 `mfg_step_attr_rules` 规则表，采用 `When(条件表达式) -> Then(公式/动作)` 的方式在只读 `FactContext` 上求值，例如当 `singleWeight > 50` 时按公式算工时，甚至直接输出 `includeNode = false` 控制节点是否生成。

- **优点**：表达力天花板，直连、查表、分段阶梯公式、条件显隐都能统一覆盖。
- **代价**：一线工艺员或文员很难独立编写和排查表达式，通常需要实施工程师介入；后端必须额外建设 AST/沙箱执行环境（防止任意方法调用、正则回溯和死循环）以及前端试算调试器。
- **定位**：**不作为一期唯一手段**，留作二期插件，以一个标准 Handler 的形态挂载到下文设计的 Hook 管道中。

### 三方案横向对比

| 维度 | 方案一：字段直连 | 方案二：维度查表矩阵 + 绑定（主力） | 方案三：规则 / 公式引擎（二期） |
| :--- | :--- | :--- | :--- |
| **物理表数量** | 1 张 | 3 张（表头 + 行数据 + 接线板） | 1~2 张 + 表达式沙箱 |
| **按材质带出多属性** | 不支持（每个产品重复填） | 原生支持（10 种材质管 1000 产品） | 支持，但配置比表格繁琐 |
| **兼容字段直连** | 原生 | 原生（`mode = DIRECT_FIELD`） | 可表达，但大材小用 |
| **分段/区间计算** | 不支持 | 支持离散档位（`RANGE` 区间列） | 支持任意连续公式 |
| **安全与排错成本** | 极低 | 低（纯数据比对，可追溯到具体行 ID） | 高（需沙箱隔离与公式试算器） |
| **一期结论** | 合并为方案二的一种模式 | **一期核心落地** | **二期作为 Hook 执行器扩展** |

---

## 3. 关键追问与数据库落盘：自定义行列矩阵在 MySQL 里怎么存？

方案二刚定下来，马上碰到一个最实际的工程追问：

> “如果不同客户查表的条件列和输出列都不一样——工厂 A 只按「材质」查，工厂 B 按「材质 + 单重区间」查，工厂 C 拿去配喷漆按「油漆类型 + 涂装遍数」查——这个矩阵在 MySQL 里是不是要给每个客户建不同列名的物理表？”

答案很明确：**绝对不需要给每个客户建表，也不需要动态 `ALTER TABLE`。**

设计思路可以概括为一句话：**物理表结构永远固定 + 表头列定义元数据化 + 行键值 JSON 化**。就像不同用户建的 Excel 表格列数、列名千差万别，底层文件格式却是同一套规范一样，MySQL 里只需要 **3 张列名永远不变、全部带 `tenant_id` 隔离的物理表**，就能承接所有租户任意维度的矩阵。

### 3.1 固定三表 DDL 设计

#### 表 1：`mfg_lookup_matrices`（表头说明书——定义“有哪些列、怎么匹配”）

```sql
CREATE TABLE IF NOT EXISTS `mfg_lookup_matrices` (
    `id`                 bigint       NOT NULL COMMENT '雪花主键',
    `tenant_id`          bigint       NOT NULL COMMENT '工厂租户 ID',
    `code`               varchar(128) NOT NULL COMMENT '矩阵编码（租户内唯一）',
    `name`               varchar(255) NOT NULL COMMENT '矩阵名称，如：热处理材质工时表',
    `key_columns_json`   text         NOT NULL COMMENT '条件列元数据定义 JSON（支持 EXACT / RANGE）',
    `value_columns_json` text         NOT NULL COMMENT '输出列元数据定义 JSON',
    `enabled`            tinyint      NOT NULL DEFAULT 1,
    `revision`           int          NOT NULL DEFAULT 1 COMMENT '乐观锁版本号',
    `updated_at`         varchar(64)  NOT NULL,
    `updated_by`         varchar(128) NOT NULL,
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_lookup_matrices_code` (`tenant_id`, `code`),
    KEY `idx_lookup_matrices_tenant` (`tenant_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

其中 `key_columns_json` 决定了每一条件列的标识、展示名、数据类型与匹配策略（`EXACT` 精确匹配 / `RANGE` 数值区间匹配）：

```json
[
  { "key": "material", "label": "产品材质", "dataType": "STRING", "matchMode": "EXACT" },
  { "key": "weight",   "label": "单件重量(kg)", "dataType": "NUMBER", "matchMode": "RANGE" }
]
```

#### 表 2：`mfg_lookup_matrix_rows`（行数据表——存具体规则行与优先级）

```sql
CREATE TABLE IF NOT EXISTS `mfg_lookup_matrix_rows` (
    `id`                 bigint      NOT NULL COMMENT '雪花主键',
    `tenant_id`          bigint      NOT NULL COMMENT '工厂租户 ID',
    `matrix_id`          bigint      NOT NULL COMMENT '所属矩阵 ID',
    `priority`           int         NOT NULL DEFAULT 100 COMMENT '匹配优先级，越小越先匹配',
    `match_keys_json`    text        NOT NULL COMMENT '条件键值对 JSON，支持 "*" 通配兜底',
    `output_values_json` text        NOT NULL COMMENT '命中后回填的工序属性 JSON',
    `enabled`            tinyint     NOT NULL DEFAULT 1,
    `remark`             varchar(512) NOT NULL DEFAULT '',
    PRIMARY KEY (`id`),
    KEY `idx_lookup_rows_matrix_priority` (`tenant_id`, `matrix_id`, `enabled`, `priority`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

三家完全不同的工厂，数据全部落在同一张 `mfg_lookup_matrix_rows` 表里，彼此靠 `tenant_id` 和 `matrix_id` 隔离：

- **工厂 A（单维度材质 → 热处理工时与静置）**：
  - `match_keys_json`: `{"material": "QT500-7"}`
  - `output_values_json`: `{"standardTime": {"mode": "fixed", "minutes": 480}, "restMinutes": 120}`
- **工厂 B（材质 + 单件重量区间 → 热处理工时、静置与默认炉组）**：
  - `match_keys_json`: `{"material": "QT500-7", "weight": {"min": 50, "max": 999, "minInclusive": true, "maxInclusive": false}}`
  - `output_values_json`: `{"standardTime": {"mode": "fixed", "minutes": 540}, "restMinutes": 180, "defaultMachineGroupId": "MG-FURNACE-A"}`
- **工厂 C（完全不局限于热处理，用于喷漆工序：油漆类型 + 涂装遍数）**：
  - `match_keys_json`: `{"paintType": "环氧富锌", "coats": "2"}`
  - `output_values_json`: `{"standardTime": {"mode": "perUnit", "minutes": 15}, "restMinutes": 240}`
- **任意工厂的兜底行（低优先级 `priority = 9999`）**：
  - `match_keys_json`: `{"material": "*", "weight": "*"}`
  - `output_values_json`: `{"standardTime": {"mode": "fixed", "minutes": 300}, "restMinutes": 60}`

#### 表 3：`mfg_step_attr_bindings`（接线板——连接工序模板、实体字段与矩阵）

```sql
CREATE TABLE IF NOT EXISTS `mfg_step_attr_bindings` (
    `id`                  bigint       NOT NULL COMMENT '雪花主键',
    `tenant_id`           bigint       NOT NULL COMMENT '工厂租户 ID',
    `step_template_id`    bigint       NOT NULL COMMENT '绑定的模板工序 ID',
    `mode`                varchar(32)  NOT NULL COMMENT 'DIRECT_FIELD | LOOKUP_MATRIX',
    `matrix_id`           bigint       NULL     COMMENT 'mode=LOOKUP_MATRIX 时指向 mfg_lookup_matrices.id',
    `field_bindings_json` text         NOT NULL COMMENT '来源字段与目标属性/矩阵列的映射关系 JSON',
    `miss_policy`         varchar(32)  NOT NULL DEFAULT 'KEEP_TEMPLATE' COMMENT '未命中策略：KEEP_TEMPLATE | FAIL',
    `enabled`             tinyint      NOT NULL DEFAULT 1,
    PRIMARY KEY (`id`),
    KEY `idx_step_attr_bindings_step` (`tenant_id`, `step_template_id`, `enabled`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

以工厂 B 为例，`field_bindings_json` 记录了矩阵每一列从哪里取数：

```json
{
  "keySources": [
    { "matrixKey": "material", "entity": "PRODUCT", "field": "CF001" },
    { "matrixKey": "weight",   "entity": "PRODUCT", "field": "singleWeight" }
  ],
  "valueTargets": [
    { "matrixValue": "standardTime",          "targetPath": "bomEditor.standardTime" },
    { "matrixValue": "restMinutes",           "targetPath": "bomEditor.restMinutes" },
    { "matrixValue": "defaultMachineGroupId", "targetPath": "defaultMachineGroupId" }
  ]
}
```

如果某工厂只想要最简单的方案一（直连），只需要把 `mode` 设为 `DIRECT_FIELD`、`matrix_id = NULL`，在 `field_bindings_json` 中直接声明 `entity + field -> targetPath + scaleFactor + fallback` 即可，不用维护两套并行的表和代码路径。

### 3.2 运行时查表核心链路

```text
模板下推/生成产品 BOM，遍历到某一道工序节点（如「热处理」）
  -> 查接线板 mfg_step_attr_bindings（按 tenant_id + step_template_id + enabled=1）
     -> 无有效绑定 -> 直接跳过，原样沿用模板默认工时与静置（零侵入、零性能损耗）
     -> mode == DIRECT_FIELD -> 从已预加载的产品快照取出字段 -> 做单位换算/兜底 -> 写入节点
     -> mode == LOOKUP_MATRIX：
        -> 按 field_bindings_json.keySources 从预加载的 EntityFactSnapshot 提取维度值：
           - 工厂 A 取出：{ material: "QT500-7" }
           - 工厂 B 取出：{ material: "QT500-7", weight: 68 }
        -> 读取 mfg_lookup_matrices 获取列匹配模式（EXACT / RANGE）
        -> 一次查询 mfg_lookup_matrix_rows（按 tenant_id + matrix_id + enabled=1, priority ASC）
        -> 内存逐行匹配 match_keys_json：
           - EXACT 列：目标值与配置值相等，或配置值为 "*"（通配）即满足
           - RANGE 列：目标数值落入 [min, max) 区间，或配置值为 "*" 即满足
           - 命中首条 priority 最小的行 -> 取出 output_values_json（记录命中 rowId 用于审计）
           - 全部未命中 -> 按 miss_policy 决定沿用模板默认值（KEEP_TEMPLATE）或直接拦截报错（FAIL）
        -> 将 standardTime / restMinutes / defaultMachineGroupId / 工艺卡参数写入当前节点
        -> 统一走现有 StandardTime.parse() 与 validateRestMinutes() 合法性校验 -> 完成
```

### 3.3 三个必须提前说清的工程边界

1. **客户用着用着中途加一列条件（比如新增“炉型”），会不会破坏历史数据？**
   不会。只需往 `mfg_lookup_matrices.key_columns_json` 追加一列元数据，完全不需要数据库 DDL 锁表。匹配引擎在解析老数据行时，凡是 `match_keys_json` 里缺少该新键的行，一律按通配符 `*`（不限）处理，既有规则无缝继续生效。
2. **条件全存在 JSON 里，不做 SQL `WHERE` 过滤会不会很慢？**
   需要结合数据体量做判断。制造业的工艺对照矩阵（材质、热处理规范、壁厚档位、炉型、油漆类型）在单个工厂、单张表内通常只有 **10~200 行**。靠联合索引 `(tenant_id, matrix_id, enabled, priority)` 一次性拉进内存，扫描几十到几百行 JSON 的耗时通常在 **2 毫秒以内**，同时规避了不同 MySQL 版本 JSON 路径索引兼容性差和范围查询难索引的问题。如果未来确实出现单张表上万行的极端场景，只需在 `mfg_lookup_matrix_rows` 上追加一列可为空的 `exact_key_hash`（对纯 `EXACT` 列的规范化键做哈希并建索引）即可平滑演进，仍然不需要拆表。
3. **为什么要把 `RANGE` 区间列放进方案二，而不是留给方案三？**
   实际调研中，“按单件重量/壁厚分档确定热处理时间”是最常见的一类准公式需求。在矩阵列元数据里原生支持 `RANGE`（`[min, max)`），用查表就能解决这类离散分档问题，避免仅仅为了“重量分 3 档”就被迫把重型公式引擎和脚本沙箱提前拉进一期。

---

## 4. 制造生命周期 Hook 管道设计

解决了“属性从哪来、怎么映射”之后，第二个核心问题是：**在模板生成产品 BOM、订单生成需求树、下达生产工单、排程派工建任务这几个节点，如何提供类似 Spring Boot 的 Hook 机制，让不同客户插入自己的前置/后置处理逻辑？**

### 4.1 拆解最核心的架构张力

原始需求里隐含着一对必须先正面拆开的张力：

- 诉求 A：希望把订单、产品、模板工艺、BOM 等上下文传给 Hook 接口，供客户按自身逻辑处理；
- 约束 B：云端只维护一套通用代码，不支持多实例部署，不能针对单客户修改并重新发布 Java 代码。

如果“供客户实现 Hook 接口”被误解为“在主工程里为每家工厂写一个 Java 实现类”，架构会立刻退化成多分支泥潭。正确的收敛方式是：**代码层只定义一套统一的 Hook 管道 SPI，租户侧通过配置表 `mfg_hook_bindings` 在同一套挂点上挂载三种层级的执行器（Handler Type）**：

| 层级 | 执行器类型 | 定位与覆盖面 | 是否需要改云端代码 |
| :--- | :--- | :--- | :--- |
| **段位 1** | **平台内置通用原子积木** | 覆盖约 **85%** 场景，一期重点交付。平台只沉淀不含任何客户硬编码的通用能力，租户按顺序拼装配置：<br>- `builtin.validate_attrs`（前置准入校验，如产品未填材质禁止生成 BOM）<br>- `builtin.conditional_attach_step`（按条件在锚点前后动态插入/跳过某模板工序，并自动重接 `parentId`）<br>- `builtin.apply_attr_mapping`（调用方案二完成字段直连或矩阵查表回填） | 否（纯数据配置） |
| **段位 2** | **安全公式处理器** | 覆盖约 **10%** 场景，二期接入（`builtin.calc_formula`），基于受限表达式 AST 沙箱做连续公式求值 | 否（纯数据配置） |
| **段位 3** | **外部函数 Webhook** | 覆盖约 **5%** 极端长尾定制。客户在外部 Serverless/独立服务部署微逻辑，平台只通过 HTTPS + HMAC 调用，**外部函数只允许返回受控的声明式补丁（Mutation Patch）**，严禁直接写库或绕过领域校验 | 否（外部独立演化） |

这样一来，95% 以上的客户差异化诉求都可以通过平台原子积木和后续公式插件以纯配置解决；真遇到极少数平台表达不了的专属逻辑，也能通过受控 Webhook 闭环，云端代码始终保持单一主干。

### 4.2 挂点分工：`BEFORE`、`AFTER_TREE_BUILT` 还是 `AFTER_COMMIT`？

以讨论最聚焦的场景——**“从模板生成产品 BOM 套时，按材质决定是否加载热处理工序并回填静置时间”**——为例，挂点不能随意选：

- **`BEFORE`（生成前）**：适合做**准入校验**（如产品缺少材质字段直接返回 422 阻止生成）或**模板路由**（按产品属性决定走哪份模板 BOM）。**不适合在这里插入热处理节点**——此时目标 BOM 树还没有实例化，节点雪花 ID、产品名拼接和父子连线都还不存在，强行在 `BEFORE` 插节点只能去伪造一套虚拟模板结构，复杂度陡增。
- **`AFTER_TREE_BUILT`（生成后、落库前的内存草稿阶段，核心推荐）**：此时通用生成器（如 `TemplateGeneration`）已经把实例化模板的脏活全部干完，内存中已经是一棵结构完整的草稿树（`List<NodeEdit>` / `SalesPartTree` / `ProductOrder`）。Hook 管道在这一步串行执行：
  1. `builtin.conditional_attach_step`：判断材质条件成立，在“粗加工”和“浇注”之间插入热处理模板节点并重接 `parentId`；
  2. `builtin.apply_attr_mapping`：用产品材质查 `mfg_lookup_matrix_rows`，回填 `standardTime`、`restMinutes`、`defaultMachineGroupId` 与工艺卡参数；
  3. 合并外部 Webhook 返回的受控 Patch（如有）。
  所有修改结束后，**强制进入制造内核既有的领域不变量校验**（`BomNormalization` 校验无环、单根、重算 `rootRatio`、`StandardTime.parse`、`validateRestMinutes`），校验不通过则整个草稿被拒绝，绝不会写入脏树。这套模式同样适用于订单需求树、生产工单和排程任务创建。
- **`AFTER_COMMIT`（事务提交后）**：仅用于异步事件通知（如通知外部大屏、ERP 下游或第三方系统），通过事务发件箱异步投递并支持失败重试，外部异常绝不能反向拖垮主事务。

### 4.3 事务、跨库与幂等工程红线

多租户制造系统的后端往往涉及跨库读取（例如产品主档及自定义字段位于主档/IoT 库，制造表位于 ERP 业务库），加上潜在的外部 Webhook 调用，如果把所有动作一股脑塞进一个 `@Transactional` 方法，会直接引发两个严重线上事故：

1. **同一普通本地事务跨物理库切换数据源失败或破坏事务边界**；
2. **在数据库写事务内同步发外部 HTTP 请求**，一旦某租户的外部 Webhook 超时抖动 5 秒，数据库连接和行锁会被持续占住，轻则单租户雪崩，重则拖垮同实例下所有工厂的连接池。

因此，完整的 Hook 执行链路必须严格拆成 **Prepare（事务外）→ Commit（单事务纯内存）→ Post-Commit（事务后异步）** 三段：

```text
入口（模板生成/下推产品 BOM | 订单生成需求树 | 下达工单 | 派工建任务）
  -> [1. Prepare 阶段 · 事务外，不持有任何 DB 锁]
     -> 查租户 Hook 绑定（mfg_hook_bindings；无绑定则零开销直接走原链路）
     -> 跨库预加载只读 EntityFactSnapshot（借助 TenantDataSourceTransactionExecutor 隔离事务，
        批量读取产品固定字段、customValues CFxxx、物料与配料方案，避免循环 N+1 查询）
     -> 若配置了外部 Webhook 类型 Hook -> 在开启写事务前带短超时（如 2s）+ HMAC 签名调用
        -> 仅接收结构化 Mutation Patch 列表（增删节点 / 改属性 / 拦截报错）

  -> [2. Commit 阶段 · 制造业务单事务内，纯内存计算]
     -> 先查幂等回执（Idempotency-Key）-> 已成功则直接重放旧结果，绝不重复触发 Hook
     -> HookPipeline.before(context)：执行 BEFORE 校验/路由 -> 失败直接抛 422 中止
     -> 核心通用逻辑：从模板或上游构建内存草稿树（List<NodeEdit> / SalesPartTree / ProductOrder）
     -> HookPipeline.afterTreeBuilt(context, draftTree)：按 sort_order 串行执行：
        -> [1] builtin.conditional_attach_step：按条件插/删工序并重接 parentId
        -> [2] builtin.apply_attr_mapping：执行直连或矩阵查表，回填工时/静置/炉组/工艺参数
        -> [3] applyExternalPatches：将 Prepare 阶段拿回的外部 Patch 合入内存草稿树
     -> 制造内核强制不变量校验（无环、单根、重算 rootRatio、工时/静置合法性）
     -> UnitOfWork 统一 flush 落库 + 写入 mfg_events 操作日志（附带 hookTrace 溯源）+ 保存幂等回执

  -> [3. Post-Commit 阶段 · 事务提交后]
     -> 异步派发 AFTER_COMMIT 通知类 Hook（发件箱/重试机制，不影响主事务）
  -> return 生成结果
```

这里有两个容易被忽略但线上排查极有用的细节：

- **幂等重放不二次跑 Hook**：写入前必须先核对幂等回执；客户端重试同一请求时直接重放历史结果，防止 Hook 重复插入节点或重复触发外部调用。
- **操作日志携带 `hookTrace`**：每次 Hook 生效改写了工时、静置或节点结构，必须在 `mfg_events` 的审计载荷里记下触发了哪条 `hookBindingId`、命中了哪张 `matrixId` 的哪一行 `rowId`，以及改写前后的字段值。否则现场工艺员看到“静置时间莫名其妙从 0 变成了 120 分钟”时，根本无从排查是模板配的还是哪条矩阵规则改的。

---

## 5. 决策演变复盘与一期落地边界

回顾整次设计讨论，架构决策实际上沿着四步逐步收口：

1. **从“给热处理做定制配置”收口为“解耦通用属性映射”**：排除了把“热处理”“材质”写进表结构或业务代码的做法，抽象出直连、维度查表矩阵、公式引擎三个梯度方案，并确认方案二既能向下兼容直连，又最匹配铸造厂“少量材质管大量产品”的真实比例。
2. **从“客户端接口回调”收口为“三段位 Hook 管道”**：直面“云端单一代码库不能按客户改代码”的约束，把 Hook 拆解为内置原子积木 + 二期公式 + 受控 Webhook Patch，并把“热处理挂载”明确落在 `AFTER_TREE_BUILT` 内存草稿阶段，且用 Prepare / Commit / Post-Commit 切清跨库与外部 HTTP 事务边界。
3. **打消“动态行列需要按客户建表”的顾虑**：用 `mfg_lookup_matrices` + `mfg_lookup_matrix_rows` + `mfg_step_attr_bindings` 固定三表模型统一承载多租户任意行列结构，并用 `EXACT` + `RANGE` + `*` 通配兼顾了精确匹配、数值分档与加列向后兼容。
4. **敲定一期最小闭环落点**：不一口气铺开所有四个生命周期入口和外部 Webhook，而是**优先落地方案二（自定义行列查表矩阵 + 兼容直连）与第一个核心 Hook——「从模板工艺生成/下推产品工艺」**。当产品表存在材质信息、模板下推涉及热处理等配置了绑定的工序时，系统自动在 `AFTER_TREE_BUILT` 阶段按材质查表设定静置时间（`restMinutes`）与标准工时（`standardTime`），通过既有领域校验并写入带 `hookTrace` 的操作日志。这套最小闭环跑通后，再按同一套管道接口平滑推广到订单需求树、生产工单和排程任务创建。

---

## 6. 代价与后续需要补齐的边界

这套设计换来了云端单一代码库下的多租户高扩展性，但也会引入几项明确的工程维护成本，在编码实现阶段需要一并封口：

1. **自定义字段元数据漂移保护**：租户可能在自定义字段管理里禁用、重命名或修改某个 `CFxxx` 的类型。如果 `mfg_step_attr_bindings` 正在引用该字段，删除/改类型前需要做引用校验或发出告警，避免运行时静默取空。
2. **矩阵区间的冲突与重叠校验**：`RANGE` 列在保存时应校验同优先级下是否存在重叠区间，同时明确同一 `priority` 多行同时命中时的稳定 tie-breaker（例如按 `id ASC`），保证查表结果始终确定。
3. **动态插删工序对树比例与在制库存的影响**：当 `builtin.conditional_attach_step` 在两道工序之间插入热处理节点时，新节点的 `parentRatio` 默认应为 `1`（继承上下游数量比例），且需明确插入后 `hasWipStock`（是否核算在制库存）与前道约束开关的默认继承口径。
4. **可观测性与试算工具**：矩阵规则与 Hook 顺序叠加后，人工心算最终生效结果会变难。一期落库结构里记录 `hookTrace` 是事后溯源的底线；前端配置界面配套一个“选定某产品一键试算命中行与最终工时/静置”的只读预览接口，能大幅降低实施和工艺员的排错成本。
