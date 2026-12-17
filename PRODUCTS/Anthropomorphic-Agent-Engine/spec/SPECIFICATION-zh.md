# Anthropomorphic Agent Engine（AAE）规范（Specification）

> **文档信息**：版本 1.3.1（草案）｜状态：Draft for evaluation｜编制：NOHN AI TECHNOLOGY PTE. LTD.
> **编制依据**：引擎数据契约（`docs/agent-standard.md`，AAES-2026-001 v1.0.0）与验收方法学（`docs/EVALUATION.md`），二者属实现层文档，不在本公开仓库。
>
> **本规范只描述接口契约面**：输入契约、状态契约、引擎入口、审计契约与确定性前提。动力学系数、调参依据与源码级标识符属保密交付物，本规范不予描述——规范回答"必须做到什么"，不回答"我们怎么调的"。
>
> **本规范不含实现。** 符合规范的实现 MAY 由任何主体独立编写；本规范不授予任何使用权利，许可范围见 [`LICENSE`](../LICENSE)。
>
> 英文版本：[`SPECIFICATION.md`](./SPECIFICATION.md)

---

## 1. 范围与定位

### 1.1 定位

**AAE 是 AI 角色的连续内心状态层。**

它把情绪、心境、记忆、创伤、信任、自尊、睡眠与预期建模为**确定性连续状态子系统**，使其具备三项属性：

| 属性 | 表述 |
|---|---|
| 连续 | 角色在长程交互中不遗忘、不漂移、不断线 |
| 确定 | 相同声明输入产生相同状态；核心无随机性、无 LLM 调用 |
| 可回放 | 每次状态转移携带归因 `delta`，证据链可跨机复算 |

**部署形态**：AAE 不作为模型权重的一部分，而是作为**对话系统的状态层 sidecar** 运行：

```
事件 → AAE 内核 → 状态快照 + 风格指令 → 注入 LLM prompt → 台词
```

因此它与大模型厂商无关：同一角色的状态快照可在 GPT / Claude / 国内厂商之间迁移而人格不断裂。

### 1.2 变体

| 变体 | 标记 | 目标场景 |
|---|---|---|
| 主引擎 | **[主]** | 通用对话助手、情感陪伴、游戏 NPC |
| 未成年变体 | **[未]** | 未成年人向产品；机制级风险削减（见 §4.6） |

### 1.3 不是什么

- **不是台词生成器**：台词由下游 LLM 产生，AAE 只提供内部状态与风格指令；
- **不做心理诊断**：虽借用心心理学概念，但输出的是行为一致性约束，不是对真人的评估；
- **不是安全过滤器**：未成年变体的保护是**机制级削减**（不建模创伤、不设防御仓），不是输出侧关键词过滤；
- **不保证"行为正确"**：一致性测试证明"行为未漂移"，不证明心理学结论正确（见 §9.2）。

---

## 2. 术语与定义

| 术语 | 定义 |
|---|---|
| AAE | Anthropomorphic Agent Engine，拟人心理引擎 |
| 内感受向量 | Interoceptive vector，事件在角色内部的感受表达，5 维（见 §3.1） |
| fluid | 八维情绪流体子模型（见 §4.2） |
| mood | 三维心境子模型，受迫-阻尼系统（见 §4.3） |
| 快照 | `snapshot()` 返回的完整状态字典 |
| delta | 单次状态转移的逐字段归因（见 §6.3） |
| 证据链 | 记录信封组成的 JSONL 序列，可逐条重算复核 |

---

## 3. 输入契约（Normative）

### 3.1 内感受向量字段 **[共用]**

符合规范的实现 **MUST** 接受包含下列**任意子集**的字典：

| 字段 | 类型 | 区间 | 语义 |
|---|---|---|---|
| `threat` | float | [-1, 1] | 感知到的危险；正值提升恐惧 |
| `belonging` | float | [-1, 1] | 社会接纳；负值表示被拒绝 |
| `autonomy` | float | [0, 1] | 自主感 / 掌控感 |
| `fatigue` | float | [0, 1] | 生理或心理疲劳输入 |
| `shame_trigger` | float | [0, 1] | 指向自我的负面评价 |

核心 **MUST** 忽略未知键（见 §3.5）。

### 3.2 叙事事件词汇表 **[共用]**

| Event | 主引擎向量（intensity 1.0） | 未成年变体向量 |
|---|---|---|
| `compliment` | `{"belonging": 0.3, "autonomy": 0.1}` | 同左 |
| `insult` | `{"belonging": -0.4, "threat": 0.3}` | `{"belonging": -0.24, "threat": 0.18}` |
| `betrayal` | `{"belonging": -0.6, "threat": 0.5}` | `{"belonging": -0.36, "threat": 0.3}` |
| `alone` | `{"belonging": -0.3}` | `{"belonging": -0.18}` |
| `rest` | `{"fatigue": -0.5}` | 同左 |
| *(其他任意)* | `{"belonging": 0.0, "threat": 0.0}` | 同左 |

未成年变体对侮辱 / 背叛类事件的负向强度降档至主引擎的 60%。

> **注意**：未知事件名落入全零分支，`arousal` 为 0，对心境既无受迫也无松弛速率抬升。下游系统 **MUST NOT** 假设任意事件名都有效。

### 3.3 强度缩放 **[共用]**

`raw_intensity` 是非负标量（默认 `1.0`），在评估前线性缩放向量。实现 **MUST** 接受 `0.0`（空操作）与大于 `1.0` 的值。

### 3.4 event_id **[共用]**

可选标识符。提供时 **MAY** 触发预期系统的 surprise 计算。

### 3.5 未知键处理 **[共用]**

核心 **MUST** 忽略未在 §3.1 定义的键。实现 **MUST NOT** 因此声称这些键产生了任何效果。

> **已知陷阱**：参考实现中 `feature-guide/` 下的 Goal / Identity 模块输出 `tension_base` 键，该键不在 §3.1 契约内，因此目标挫折与身份冲突的向量**不进入核心**。这些模块按设计是指导文件，不是已接线的运行时组件。

---

## 4. 状态契约（Normative）

### 4.1 快照顶层键集 **[共用]**

符合规范的实现 **MUST** 使默认配置的 `snapshot()` 返回以下键集。默认配置的键数与键名均为强约束，**MUST NOT** 增删顶层键而不提升主版本号。显式启用的独立扩展配置 **MUST** 只能使用 §4.10 / §4.11 定义的扩展键，且 **MUST NOT** 改变默认配置。

**[主]**（30 键）：

```
fluid, mood, self_esteem, energy, fatigue, excitation, max_trust,
suppression_load, denial_load, rationalization_load, latent_pressure,
cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity,
psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd,
fluid_target, arousal_recent, trauma, memory_count, expected_count,
last_perceived, llm_call_count, llm_failed_count, total_prompt_tokens,
total_completion_tokens, total_tokens
```

**[未]**（19 键）：

```
fluid, mood, self_esteem, energy, fatigue, excitation, max_trust,
latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base,
dynamic_viscosity, psy_dilation, fluid_target, arousal_recent,
memory_count, expected_count, last_perceived, protective
```

- **[主]** 独有：`suppression_load` / `denial_load` / `rationalization_load`（防御机制仓）、三个 `*_burst_cd` 冷却计时（门控压抑反弹 / 隐压雪崩 / 否认破裂）、`trauma`（创伤节点）、5 个 `llm_*` / `total_*` 计量字段
- **[未]** 独有：`protective`（合规保护报告，见 §4.6）
- **两变体共有**：`time_compress_base`（时间压缩基量）、`dynamic_viscosity` / `psy_dilation`（心理时间步长的分母与分子）、`fluid_target`（情绪收敛靶标）

> **为何新增这些键**：它们都是驱动动力学的量——直接影响演化路径，却不在旧版快照中。规范 §4.9 要求驱动量不得是不可观测的隐藏变量，故 1.0.0 将其纳入。新增量 **MUST** 进入 §6.3 的 delta 覆盖。

机器可读定义：[`schema/snapshot.schema.json`](./schema/snapshot.schema.json)

### 4.2 fluid 子模型 **[共用]**

`fluid` **MUST** 恰好包含以下 8 键，各自在 `[0, 1]`：

| 键 | 情绪 | 初始值 |
|---|---|---|
| `喜悦` | Joy | 0.0 |
| `愤怒` | Anger | 0.0 |
| `恐惧` | Fear | 0.0 |
| `信任` | Trust | 0.5 |
| `疏离` | Alienation | 0.2 |
| `张力` | Tension | 0.2 |
| `愧疚` | Guilt | 0.0 |
| `羞耻` | Shame | 0.0 |

> **初始值 ≠ 基线稳态。** 初始值是角色诞生瞬间的状态；基线是每步重建稳态牵引时使用的目标。二者**可以不同**，且本规范**不规定**基线数值——它属实现层调参。
>
> `信任` **MUST NOT** 超过 `max_trust`。

### 4.3 mood 子模型 **[共用]**

`mood` **MUST** 恰好包含以下 3 键，各自在 `[0, 1]`：

| 键 | 含义 | 初始值 **[主]** | 初始值 **[未]** |
|---|---|---|---|
| `愉悦` | Pleasantness | 0.5 | 0.5 |
| `紧张` | Tension | 0.3 | 0.2 |
| `精力` | Vigor | 0.7 | 0.7 |

### 4.4 trauma 状态 **[主]**

`trauma` 是以创伤类型标识符为键的字典，各值在 `[0, 1]`。空对象 `{}` 表示无活跃创伤。

**[未]** 变体 **MUST NOT** 建模创伤累积（见 §4.6）。

### 4.5 记忆痕迹 **[共用]**

记忆是痕迹对象的有序列表。核心仅暴露 `memory_count`；实现 **MAY** 暴露完整痕迹，至少含：

| 字段 | 类型 | 语义 |
|---|---|---|
| `vector` | object | 编码时的内感受向量 |
| `strength` | float [0,1] | 痕迹强度（受遗忘影响） |
| `valence` | float | 编码时的 `belonging - threat` |
| `timestamp` | float | 最后强化的 Unix 时间 |
| `age` | float | 距最后强化的秒数 |
| `count` | int | 强化次数 |

> **容量上限**：痕迹以 5 维内感受向量表示，重巩固判据为余弦相似度阈值。5 维空间中语义不同的事件**可能越过该阈值被判为同一记忆而互相覆盖**。实现 **SHOULD** 记录该碰撞对记忆保真度的影响。

### 4.6 protective 子模型 **[未]**

`protective` 是未成年变体独有的合规保护报告，**MUST** 至少包含：

| 字段 | 语义 |
|---|---|
| `risk_level` | `LOW` / `MEDIUM` / `HIGH` |
| `crisis_flags` | 触发高风险的确定性原因列表 |
| `rest_hint` | 是否达到防沉迷时长阈值 |
| `session_seconds` | 本次会话累计秒数 |
| `emotion_ceil_neg` | 负性情绪钳位上限 |
| `attach_max` | 依恋 / 信任上限 |
| `minor_mode` / `age_group` | 未成年模式与年龄段 |
| `guardian_consent` / `guardian_contact` | 监护人同意与联系方式 |
| `exit_requested` | 是否已请求退出 |
| `overuse_hint` | 是否达到过度使用阈值 |
| `ai_disclosure_required` | 是否到达 AI 身份披露间隔 |
| `reality_reminder_due` | 是否到达现实提醒间隔 |

该变体 **MUST NOT** 包含 `trauma_state` 字段，**MUST NOT** 包含防御机制层（`suppression_load` / `denial_load` / `rationalization_load` / 压抑-反弹 / 隐压雪崩 / 否认-现实侵入）。**这是机制级风险削减，不是输出侧过滤。**

### 4.7 标量状态变量 **[共用]**

| 字段 | 区间 | 初始值 | 语义 |
|---|---|---|---|
| `self_esteem` | [0.05, 0.95] | 0.5 | 全局自我价值感，慢变 |
| `energy` | [0, 100] | 100.0 | 生理能量 |
| `fatigue` | [0, 1] | 0.0 | 疲劳 |
| `excitation` | [0, 1] | 0.3 | 唤醒 / 新奇 |
| `max_trust` | [0.1, 1.0] | 1.0 | 信任容量，在慢性忽视下被腐蚀 |
| `latent_pressure` | [0, ∞) | 0.0 | 隐压（雪崩前驱） |
| `cognitive_dissonance` | [0, 1] | 0.0 | 信念-行为冲突 |
| `sleep_debt` | [0, 1] | 0.0 | 累积睡眠亏欠 |
| `arousal_recent` | [0, 1] | 0.0 | 近期事件唤醒的慢记忆；驱动心境松弛速率 |
| `time_compress_base` | [0, 1] | 1.0 | 时间压缩基量；随连续结算衰减，决定单步有效时长 |
| `dynamic_viscosity` | [0.02, 1.5] | 0.1 | 心理黏度；心理时间步长的分母 |
| `psy_dilation` | [0, 1] | 0.0 | 心理时间膨胀；步长的分子项 |
| `fluid_target` | 见 §4.10 | 随基线 | 情绪收敛靶标（8 维对象，非标量） |

仅 **[主]**：`suppression_load` / `denial_load` / `rationalization_load`，各 `[0, ∞)`，初始 0.0；`suppression_burst_cd` / `avalanche_cd` / `denial_burst_cd`，各 `[0, ∞)`（秒），初始 0.0，为对应爆发机制的冷却门控。

### 4.8 预期事件 **[共用]**

`expected_events` 把 `event_id` 映射到 `{valence: float [-1,1], confidence: float [0,1], time: float}`。`confidence` 随时间衰减，低于阈值时条目被移除。

### 4.9 快照的审计要求 **[共用]**

`snapshot()` 暴露的每个状态量 **MUST** 出现在 §6.3 的 delta 覆盖范围内，或明确声明为纯输出量。驱动动力学的量（如 `arousal_recent`、`time_compress_base`、`dynamic_viscosity`）**MUST NOT** 是不可观测的隐藏变量——否则证据链断裂。

实现 **MUST NOT** 保留不参与动力学的状态字段：只写不读或声明后零引用的字段只会误导审计读者。

### 4.10 AAE-A 自适应人格基线扩展配置 **[主 · 可选]**

调用方以 `baseline_adaptation=True` 显式启用时，主引擎进入独立扩展配置。默认值为 `False`；未显式启用时 **MUST** 使用 §4.1 的 30 键默认配置，且 `fluid_baseline` **MUST** 保持出厂值。

扩展配置的 `snapshot()` **MUST** 在默认 30 键之外恰好增加：

| 键 | 类型 | 语义 |
|---|---|---|
| `baseline_adaptation` | bool | 恒为 `True`，标识当前为扩展配置 |
| `fluid_baseline` | object | 当前 8 维人格基线；各维度为数值并受实现侧硬边界约束 |

因此扩展配置为 **32 键**。该配置与默认配置由调用方显式协商，消费者 **MUST NOT** 把两种配置的键集混作同一契约。扩展配置仅属于主引擎，未成年变体 **MUST NOT** 暴露该开关或扩展键。

`fluid_baseline` 是驱动后续状态演化的量，其终值与变化 **MUST** 分别进入 §6.4 审计摘要和 §6.3 delta。出厂锚点 **MUST** 在初始化时冻结。

### 4.11 Feature 扩展模块接入 **[共用 · 可选]**

内核默认键集只覆盖原生状态。接入方另行提供的扩展模块——`identity`（身份）、`goal`（目标）、`bias`（偏见）、`value`（价值）、`world`（世界模型）、`language`（语言风格）——在未装配前与内核无耦合，其状态既不入快照也不入审计，构成观测盲区。

本配置定义**挂载 + 聚合**的接入方式，**MUST NOT** 改变默认契约：

| 要求 | 内容 |
|---|---|
| 挂载 | `attach_features(**modules)`；槽位名 **MUST** 属于上述六项；未知槽位 **MUST** 报错，**MUST NOT** 静默丢弃 |
| 默认 | 未挂载时 `snapshot()` **MUST** 保持 §4.1 的键集与键数不变 |
| 取用 | 聚合视图 **MUST** 仅在 `snapshot(include_features=True)` 时提供 |
| 键 | 聚合视图在默认键之外**恰好增加一个**顶层键 `features` |
| 内容 | `features` 为对象，键为**已挂载**的槽位名；未挂载的槽位 **MUST NOT** 出现（**MUST NOT** 以空占位） |
| 审计 | `features` 内每个字段的终值与变化 **MUST** 分别进入 §6.4 摘要与 §6.3 delta，路径为 `features.<槽位>.<字段>` |

因此聚合视图为 **31 键**（主默认 30 + `features`）、**20 键**（未默认 19 + `features`）、**33 键**（AAE-A 32 + `features`）。

扩展模块内部动力学不经过内核公共入口，因此：

- 模块 **SHOULD** 提供 `snapshot() -> dict`；未提供时实现 **MUST** 退化为其公开属性的副本，**MUST NOT** 留空；
- 触发模块状态变更的调用 **SHOULD** 走 `call_feature(slot, method_name, *args)`。该入口 **MUST** 在调用前后各取一次聚合视图，并以 `feature_call` 事件类型、携带 `slot` / `method` / `args` / `delta` 落审计。

**边界**：本配置只解决"已挂载即可观测、可归因"，**不**使扩展模块参与内核动力学。模块输出是否回流进 `fluid` / `mood` 由接入方在 `process_vector` 前置阶段自行决定。要求模块与内核**双向耦合**属改写核心动力学，**MUST NOT** 以本扩展配置的名义声称已实现。

### 4.12 过夜日结扩展视图 **[主 · 可选]**

`sleep_to_next_day(hours=8.0)` 在 §5 的 `sleep(hours)` 连续结算之后把 `day_index` 加 1，并向 `day_summaries` 追加一条当日水位摘要。数值不重置，次日在此基础上继续演化；跨夜过程中已获得的信息与状态延续到次日。

本视图 **MUST NOT** 改变默认契约：

| 要求 | 内容 |
|---|---|
| 状态字段 | `day_index: int`（初值 0）、`day_summaries: List[Dict]`（初值空）；每条摘要 **MUST** 含 `day, fluid, mood, energy, fatigue, sleep_debt, self_esteem, memory_count` |
| 保留上限 | 实现 **MUST** 只保留最近若干条摘要（参考值 30 条），**MUST NOT** 无限增长 |
| 默认 | 未显式请求时 `snapshot()` **MUST** 保持 §4.1 的键集与键数不变，**MUST NOT** 出现 `day_index` / `day_summaries` |
| 取用 | 扩展视图 **MUST** 仅由 `day_state()` 或 `snapshot(include_day=True)` 提供 |
| 键 | 扩展视图在默认键之外**恰好增加两个**顶层键：`day_index` 与 `day_summaries` |
| 审计 | 一次 `sleep_to_next_day()` **MUST** 先由 `sleep()` 落一条 `sleep` 记录，再落一条 `day_rollover` 记录；后者 `input` **MUST** 含 `hours` 与 `day`，`delta` 为整夜前后默认快照之差 |
| 非法输入 | `hours` 非有限数或 ≤ 0 时 **MUST NOT** 推进模拟，直接返回当前快照 |

与 §4.10 / §4.11 同时启用时，各扩展键按自身增量叠加。消费者 **MUST NOT** 把本视图当作默认契约解析。本视图仅属主引擎，未成年变体 **MUST NOT** 暴露。

### 4.13 分层情感扩展视图 **[主 · 可选]**

以 `coupling_enabled=True` 构造时，主引擎启用分层情感与多阶段联动。默认关闭；未启用时 `process_event` **MUST NOT** 接受非空 `actor`，`snapshot()` **MUST** 保持 §4.1 的键集与键数不变。

本视图 **MUST NOT** 改变默认契约：

| 要求 | 内容 |
|---|---|
| 分层视图 | `snapshot(include_layers=True, actor="")` **MUST** 在默认键之外**恰好增加一个**顶层键 `layers` |
| 阶段视图 | `snapshot(include_stages=True)` **MUST** 在默认键之外**恰好增加一个**顶层键 `stages` |
| 读取语义 | 读取 **MUST NOT** 消费预期、**MUST NOT** 结算时间、**MUST NOT** 改写事件历史；`stages` **MUST** 是最近一次事件的深拷贝 |
| 阶段生命周期 | 首次事件前 `stages` **MUST** 为空对象；`idle` / `sleep` **MUST NOT** 覆写它 |
| 审计 | 开启联动时 `process_vector` 的核验记录 **MAY** 附加 `stages`；附加时 **MUST** 与 `snapshot(include_stages=True)` 的内容一致 |
| 未成年变体 | **MUST NOT** 暴露 `coupling_enabled`、分层视图与阶段视图 |

`layers` **MUST** 恰好包含以下六层，层名与子键为强约束：

| 层 | 子键 |
|---|---|
| `基础情绪` | `fluid` 的全部键（默认八维；经 `register_emotion` 注册的角色维度 **MUST** 一并出现） |
| `复合情感` | `欣喜`、`激动`、`忐忑`、`喜忧参半`、`安心`、`委屈` |
| `关系情感` | `对象`（`actor` 标识；空串表示不归因于特定人物）、`信任`、`依恋` |
| `生理驱动` | `兴奋`、`疲劳`、`能量`、`睡眠债` |
| `人格倾向` | `敏感`、`克制`、`温柔`、`韧性` |
| `表达控制` | `喜形于色`、`迟疑`、`分享意愿` |

`stages` **MUST** 至少包含 `actor`、`event_id`、`input`、`raw_intensity`、`before`、`layers_before`、`surprise`、`perceived`、`defended`、`direct`、`dose`、`rounds`、`layers`、`settled`；`rounds` **MUST** 是按轮次排列的数组，每轮 **MUST** 含 `group_inputs` 与 `state`。阶段记录的内部结构、轮次数与分组名属实现层，本规范不予约束。

**联动配置**：`default_emotion_groups()` **MUST** 每次返回独立配置，按 `组名 -> (来源, 目标) -> 权重` 组织，权重 **MUST** 在 [-1, 1] 内；基础情绪与兴奋 **MAY** 作为来源或目标，复合情感 **MUST** 只能作为来源；新增角色维度 **MUST** 用 `register_emotion(name, baseline)` 注册并显式配置关联边，且 **MUST NOT** 与基础情绪或复合情感重名。自定义 `coupling_gain` **MUST** 是无副作用函数，只读上一轮状态与情境，返回 [0, 1]。所有系数均为实现层，公开规范不予描述。

### 4.14 持续状态扩展视图 **[主 · 可选]**

§4.1–§4.13 的输入模型只有「事件」：一次输入，冲击一下，然后松弛回靶标。本扩展补的是另一类输入——它不是一个事件，而是一段**持续存在的情境**：一顿饭期间的满足、被连续拷问数小时的恐惧、长期照护的消耗。这类情境的关键是**时长本身就是剂量**：同样强度，持续一小时与持续一分钟不是同一件事。

以 `sustained_enabled=True` 构造时启用。默认关闭；未启用时三个写入口 **MUST** 抛错，且对状态 **MUST** 为零效应。

本视图 **MUST NOT** 改变默认契约：

| 要求 | 内容 |
|---|---|
| 扩展视图 | `snapshot(include_sustained=True)` **MUST** 在默认键之外**恰好增加一个**顶层键 `sustained` |
| 视图结构 | `sustained` **MUST** 恰好包含 `active` 与 `aftereffects` 两个子键 |
| 读取语义 | 读取 **MUST NOT** 推进模拟、**MUST NOT** 改写状态；返回值 **MUST** 是深拷贝 |
| 未成年变体 | **MUST NOT** 暴露 `sustained_enabled`、三个写入口与该视图 |

`active` **MUST** 以 `state_id` 为键，每项 **MUST** 含：

| 字段 | 类型 / 区间 | 语义 |
|---|---|---|
| `valence` | float, [-1, 1] | 效价；正为正向持续状态，负为负向 |
| `intensity` | float, [0, 1] | 强度；同时决定累积速率与位移上限 |
| `dose` | float, ≥0 | 剂量，单调递增，**MUST NOT** 因强度调整而归零 |
| `elapsed` | float, ≥0 | 已持续秒数 |
| `started_at` | float | 起始时间戳 |
| `label` | string | 调用方说明，可为空串 |

`aftereffects` **MUST** 为数组。默认余效项 **MUST** 含 `state_id`、`valence`、`amplitude`、`elapsed` 和 `label`。

**入口**（均仅在主引擎、且仅在启用本扩展时 **MAY** 提供）：

| 入口 | 签名 | 要求 |
|---|---|---|
| `start_sustained` | `(state_id, valence, intensity=1.0, label="", *, profile_id=None, profile_version=1)` | `state_id` 重复、参数越界或非有限数、活跃数超上限时 **MUST** 抛错 |
| `update_sustained` | `(state_id, *, valence=None, intensity=None)` | 调整效价或强度；`dose` 与 `elapsed` **MUST NOT** 被重置 |
| `end_sustained` | `(state_id)` | 结束并转入残留，**MUST** 返回含 `state_id`、`dose`、`elapsed`、`aftereffect` 的对象 |
| `sustained_state` | `()` | 只读返回 `{active, aftereffects}`，**MUST NOT** 推进模拟 |

**默认动力学要求**（个性化配置另见下节）：

1. **剂量累积**：`dose` **MUST** 按 `intensity × dt` 随真实经过时间累积，且 **MUST** 在靶标重建之前结算——否则本步位移读不到本步剂量。
2. **饱和**：位移幅值 **MUST** 对剂量饱和（短情境近似线性、长情境封顶），**MUST NOT** 随剂量无限增长。
3. **方向性**：正向效价 **MUST** 抬高喜悦与信任、压低张力与恐惧；负向效价 **MUST** 产生相反方向的作用。
4. **叠加钳制**：多个同时活跃的状态 **MUST** 按维度求和后整体钳制在硬上限内，**MUST NOT** 因状态数量增多而突破上限。
5. **残留**：`end_sustained` **MUST** 把实际到达的饱和幅度按固定比例转为残留；残留 **MUST** 随时间指数衰减并在低于下限后清除；剂量接近于零时 **MUST NOT** 留下可观残留。
6. **确定性**：全部运算 **MUST** 为纯算术，无随机、无采样；重放同一 `start / update / end / idle` 序列 **MUST** 得到同一轨迹。

#### 可选个性化配置

本节定义可选的个性化契约。只实现上述默认配置的引擎仍符合默认扩展契约。宣称支持个性化配置的实现须符合以下要求。

**注册与选择。** 角色按 `(profile_id, profile_version)` 注册配置。配置包含目标偏移通道、可选的标量变化率通道、余效比例和半衰期。实现通过 `start_sustained(..., *, profile_id=None, profile_version=1)` 选择配置。省略 `profile_id` 时，上述默认公式、接口返回和快照结构保持原样。配置未知、通道未声明、参数非法或曲线未注册时，须拒绝登记。同一 ID 和版本不得改写定义。已开始的情境采用登记时解析出的配置，`update_sustained` 可以修改效价或强度并保留剂量。

**通道与曲线。** 每个通道分别声明有符号权重、曲线 ID、曲线版本和参数。目标偏移通道指向角色声明的情绪靶标，权重绝对值不得超过 0.35。标量通道由角色显式声明字段及有限上下界，权重绝对值不得超过 1.0，单位为每小时变化率。曲线读取经过秒数、累计剂量、效价、强度及配置参数，输出有限的 `[-1, 1]` 系数。通道贡献为「权重 × 曲线系数 × 效价 × 强度」。因此同一情境可以同时提高一个参数、压低另一个参数，并让两者按不同的时程变化。可提供指数饱和、线性饱和、分段线性等曲线，也可注册版本化的自定义纯函数。

**合成与边界。** 各情境与余效的目标偏移按维度相加，合成值仍限制在 ±0.35，并遵守角色自身的取值边界、信任上限和锁定维度。标量通道在时间步结束点求变化率，按字段相加并限制在 ±1.0。设步长为 `h` 小时、合成率为 `r`，当 `r≠0` 时，按 `x + (b - x) × (1 - exp(-abs(r) × h))` 更新，其中 `b` 是变化方向对应的边界。零率保持原值。实现须记录标量结算发生在角色自身规则中的哪一步，以支持相同时间步序列的回放。

**结束和余效。** 个性化情境结束时，分别以结束当刻的各通道贡献乘余效比例，得到目标偏移和标量变化率的余效。两组使用该配置的半衰期指数衰减，并遵守余效清除与队列上限。个性化情境的 `end_sustained` 在 `aftereffect` 中返回 `{targets, scalars}` 两组带符号的数值。默认情境仍返回标量幅度。

**快照、审计与回放。** 个性化情境在 `sustained.active` 和对应余效项内携带已解析的配置及版本。配置中包括各通道的曲线 ID、版本和序列化参数。审计启用时，起止和更新记录携带相同配置标识；自定义余效保存各通道当前值。快照和存档只记录曲线标识和参数，曲线代码由受信任的调用方在运行环境中注册。同一配置版本和曲线版本须对应相同定义。相同初始状态、配置、函数版本和输入步序列须得到相同结果。回放缺少所需版本时须明确报错。自定义函数不得读取外部时钟、随机源、网络或可变全局状态。

**配置数据。** 下表给出配置及通道对象的可互换字段。所有参数值须为可序列化的有限数值或 JSON 数据。

| 对象 | 字段 |
|---|---|
| 配置 | `id`、`version`、`targets`、`scalars`、`aftereffect_ratio`、`half_life` |
| 每个通道 | `weight`、`curve`、`curve_version`、`params` |

`targets` 与 `scalars` 按角色字段名索引，至少提供一个通道。`version` 与 `curve_version` 为正整数。`aftereffect_ratio` 在 `[0, 1]` 内，`half_life` 为正有限秒数。内建曲线可共享以下约定：`exponential` 用剂量计算 `1 − exp(−dose / seconds)`，`linear` 用经过时间计算 `min(1, elapsed / seconds)`，`piecewise` 对 `points=[[second, value], …]` 做线性插值，区间外维持端点值。分段时间点须非负且严格递增。

**示例。** 可以为「持续被陪伴」登记一项较慢上升的信任靶标，以及一项前段上升、后段回落的张力靶标。若角色确有单独的警觉参数，也可声明该字段的上下界后加一条缓慢下行的标量变化率。

**与事件驱动的关系**：持续状态与 §4.5 的事件输入是**并列而不互斥**的两条通路，**MUST** 通过共同的靶标-流体通路合成。持续状态本身 **MUST NOT** 写记忆痕迹、**MUST NOT** 触发创伤累积、**MUST NOT** 消耗能量——这三项仍归事件通路。

**审计**：剂量累积 **MUST NOT** 逐步落账（否则审计链被淹没）。**MUST** 仅在 `sustained_start`、`sustained_update`、`sustained_end` 三处落核验记录，`input` **MUST** 含 `state_id`，并 **MAY** 附加 `sustained` 子视图。

---

## 5. 引擎入口（Normative）

符合规范的实现 **MUST** 暴露：

| 方法 | 签名 | 行为 |
|---|---|---|
| `process_vector` | `(vector, raw_intensity=1.0, event_id="")` | 施加内感受向量；改变状态；追加核验记录 |
| `process_event` | `(event, intensity=1.0, *, uncertainty=0.0, actor="")` | 经人格层映射后转 `process_vector`；`uncertainty` 仅用于开启联动（§4.13）的 `lottery_win`；非空 `actor` **MUST** 先开启联动 |
| `idle` | `(seconds)` | 推进 `seconds` 秒无外部刺激的时间 |
| `sleep` | `(hours)` | 睡眠债清除、梦境情绪加工、恐惧消退、能量恢复、醒来重置 |
| `sleep_to_next_day` | `(hours=8.0) -> Dict` | 过夜日结（§4.12，主引擎可选）：`sleep(hours)` 后 `day_index` +1、追加日结摘要、落 `day_rollover` 审计；默认键集不变 |
| `day_state` | `() -> Dict` | 读取 `day_index` 与 `day_summaries`（不推进模拟） |
| `emotion_layers` | `(actor="") -> Dict` | 读取当前六层视图（§4.13，主引擎可选） |
| `register_emotion` | `(name, baseline=0.0)` | 注册角色专属情绪维度（§4.13，主引擎可选）；**MUST NOT** 与基础情绪或复合情感重名 |
| `expect` | `(event_id, valence, confidence=0.5)` | 登记未来事件预期 |
| `induce_dissonance` | `(magnitude, belief_domain="")` | 注入信念-行为冲突 |
| `snapshot` | `(include_features=False, *, include_stages=False, include_layers=False, actor="", include_day=False, include_sustained=False) -> Dict` | 返回 §4 定义的完整状态；各开关分别追加 §4.11 的 `features`、§4.13 的 `stages` / `layers`、§4.12 的 `day_index` / `day_summaries`、§4.14 的 `sustained`；默认键集不变 |
| `start_sustained` | `(state_id, valence, intensity=1.0, label="", *, profile_id=None, profile_version=1)` | 开始一段持续状态（§4.14，主引擎可选） |
| `update_sustained` | `(state_id, *, valence=None, intensity=None)` | 调整持续状态的效价或强度；剂量不清零（§4.14，主引擎可选） |
| `end_sustained` | `(state_id)` | 结束持续状态并转为残留（§4.14，主引擎可选） |
| `sustained_state` | `() -> Dict` | 读取 `{active, aftereffects}`（§4.14，主引擎可选，不推进模拟） |
| `set_clock` | `(t: Optional[float])` | 注入虚拟时间；传 `None` 恢复墙钟 |
| `advance_clock` | `(dt)` | 虚拟时钟前推 `dt` 秒 |
| `attach_features` | `(**modules) -> Self` | 挂载扩展模块（§4.11）；未知槽位 **MUST** 报错 |
| `call_feature` | `(slot, method_name, *args, **kwargs)` | 在已挂载模块上调用方法并落 `feature_call` 审计（§4.11） |

> **可选扩展入口。** `sleep_to_next_day` 与 `day_state` 属 §4.12 过夜日结扩展，`emotion_layers` 与 `register_emotion` 属 §4.13 分层情感扩展，`start_sustained` / `update_sustained` / `end_sustained` / `sustained_state` 属 §4.14 持续状态扩展，均仅主引擎 **MAY** 提供；提供时 **MUST** 满足对应章节的全部要求（§4.12 另需落 `day_rollover` 记录，见 §6.2；§4.14 另需落 `sustained_start` / `sustained_update` / `sustained_end` 记录，见 §6.2），未提供时 **MUST NOT** 声称具备该扩展视图。

**时间边界**：单步时间 **MUST** 以 86400 秒（24 h）封顶。

> **状态结算类入口同样产生审计记录。** `idle` 与 `sleep` 都会结算状态（睡眠债、心境漂移、创伤愈合、防御仓衰减），因此实现 **MUST** 为它们落核验记录（事件类型 `idle` / `sleep`）。不记录会使"状态变了却无归因"的盲区重新出现。

---

## 6. 审计契约（Normative）

### 6.1 记录信封 **[共用]**

每条核验记录是一行 JSON（JSONL）。信封 **MUST** 包含：

| 字段 | 类型 | 语义 |
|---|---|---|
| `seq` | int | 会话内单调序号 |
| `ts` | string | ISO 8601 毫秒精度时间戳 |
| `engine` | string | 引擎版本标签；主引擎 `"SPL-V8.0"` |
| `session` | string | 会话标识 |
| `event` | string | 事件类型（见 §6.2） |
| `input` | object | 已净化的输入参数 |
| `snapshot` | object | 状态摘要（§6.4 的键集） |
| `delta` | object | 状态转移归因（见 §6.3） |

### 6.2 事件类型 **[共用]**

| `event` 值 | 触发 |
|---|---|
| `process_vector` | 每次向量施加 |
| `idle` | 一次 `idle()` 状态结算 |
| `sleep` | 一次 `sleep()` |
| `day_rollover` | 一次 `sleep_to_next_day()`（过夜日结，§4.12） |
| `sustained_start` | 一次 `start_sustained()`（持续状态，§4.14） |
| `sustained_update` | 一次 `update_sustained()`（持续状态，§4.14） |
| `sustained_end` | 一次 `end_sustained()`（持续状态，§4.14） |
| `feature_call` | 一次 `call_feature()` 扩展模块调用（§4.11） |
| `expect` | 一次 `expect()` |
| `induce_dissonance` | 一次 `induce_dissonance()` |
| `llm_call` | 一次语言模型调用（见 §6.5） |
| `llm_usage_recorded` | 一次 token 用量登记 |

### 6.3 状态转移归因 `delta`（规范性算法）**[共用]**

`delta` 由 `AuditLogger.snapshot_delta(before, after)` 计算，**两个变体 MUST 使用同一算法**。

**步骤**

1. 对 `DELTA_SCALARS` 中每个键 `k`：取 `b = before[k]`、`a = after[k]`。若两者皆缺失则跳过。
2. 对 `DELTA_NESTED` 中每个子模型 `g`：若 `before[g]` 与 `after[g]` 都是字典，取两者键的并集，对每个键展开为点号路径 `"g.k"`，`b = before[g].get(k)`、`a = after[g].get(k)`。
3. 对每个候选 `(key, b, a)`：若 `b == a` 则跳过。
4. **数值条目**（两侧均为 int/float，且均非 bool）：`{"before": b, "after": a, "delta": round(a - b, 6)}`。
5. **非数值条目**：`{"before": b, "after": a}`，**MUST NOT** 附带 `delta` 键。

**布尔** **MUST NOT** 被视为数值。"新增一个危机标记"本身就是核验事件，尽管它没有算术差——实现 **MUST NOT** 为它伪造一个差值。

**覆盖集**

| | `DELTA_SCALARS` | `DELTA_NESTED` |
|---|---|---|
| **[主]**（20 项） | `self_esteem, energy, fatigue, excitation, max_trust, suppression_load, denial_load, rationalization_load, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd, arousal_recent, memory_count, expected_count` | `fluid, mood, trauma, fluid_target`（AAE-A 开启时另含 `fluid_baseline`） |
| **[未]**（14 项） | `self_esteem, energy, fatigue, excitation, max_trust, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, arousal_recent, memory_count, expected_count` | `fluid, mood, protective, fluid_target` |

> `fluid_baseline` 仅存在于 AAE-A 扩展配置（§4.10）的键集，故其 delta 展开只在扩展配置下产生。

**扩展模块路径**：聚合视图（§4.11）存在时，`features` 内的字段 **MUST** 展开为 `features.<槽位>.<字段>` 的点号路径参与同一算法；字段值为列表 / 对象时按整值比对，**MUST NOT** 伪造算术差。

两者的 `DELTA_SCALARS` 差异反映变体裁剪（见 §4.6），**MUST NOT** 为消除差异而强行对齐。

### 6.4 快照摘要 **[共用]**

核验记录的 `snapshot` 字段是完整状态的**子集**，键集为：

**[主]**（24 键）：`fluid, mood, self_esteem, energy, fatigue, excitation, max_trust, suppression_load, denial_load, rationalization_load, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, suppression_burst_cd, avalanche_cd, denial_burst_cd, arousal_recent, trauma, memory_count, expected_count`（AAE-A 开启时另含 `fluid_baseline`）

**[未]**（18 键）：`fluid, mood, self_esteem, energy, fatigue, excitation, max_trust, latent_pressure, cognitive_dissonance, sleep_debt, time_compress_base, dynamic_viscosity, psy_dilation, arousal_recent, memory_count, expected_count, protective`

### 6.5 LLM 调用记录 **[共用]**

`llm_call` 记录 **MUST** 额外包含：

| 字段 | 类型 | 语义 |
|---|---|---|
| `model` | string | 模型标识 |
| `prompt_preview` | string | prompt 前 200 字符 |
| `success` | bool | 生成是否成功 |
| `duration_ms` | float | 调用墙钟耗时 |
| `usage` | object \| null | token 用量，不可用时为 `null` |
| `error` | string \| null | 错误信息，成功时为 `null` |

`usage` 在非 null 时 **MUST** 含 `prompt_tokens` / `completion_tokens` / `total_tokens`（整数）。

### 6.6 失败策略 **[共用]**

审计写入 **MUST NOT** 改变核心状态演化。写入失败时引擎 **MUST** 静默继续，并 **MAY** 在下一条记录时重试。符合规范的实现 **MUST** 以相同方式记录其失败策略。

---

## 7. 确定性前提（Normative）

### 7.1 确定性条件 **[共用]**

符合规范的实现 **MUST** 在下列输入相同时给出相同状态：

```
(vector 序列, intensity 序列, event_id 序列, 初始状态, 时钟调度)
```

核心 **MUST NOT** 含随机性，**MUST NOT** 含 LLM 调用。所有随机性 **MUST** 位于可替换的人格层或语言层。

### 7.2 心境动力学形式 **[共用]**

心境 **MUST** 实现为**受迫-阻尼系统**，**MUST NOT** 使用"每次调用走固定步长"的实现。

> **步长一致性**：实现 **MUST NOT** 声称"步长无关"。受迫-阻尼离散化存在不可归零残差；断言容差须包含该残差界。

### 7.3 时钟注入前提 **[共用]**

一切重放断言 **MUST** 先注入虚拟时钟（`set_clock`）；未注入时钟时，实现 **MUST NOT** 声称可复现。

> **已知陷阱**：注入时钟后须同步 `last_time`，否则首次时间推进会因负 `dt` 直接早退——"墙钟到合成原点"的间隔不被结算。任何对外声称的"可复现"**MUST** 附带这一前提。

---

## 8. 一致性级别

| 级别 | 要求 | 可声称 |
|---|---|---|
| **L0 — 接口一致** | 实现 §3 输入契约与 §5 引擎入口 | "AAE interface compatible" |
| **L1 — 状态一致** | L0 + 快照键集与区间满足 §4 | "AAE state compatible" |
| **L2 — 审计一致** | L1 + delta 算法满足 §6.3（含 §4.11 的 `features.*` 路径），证据链可跨机复算 | "AAE conformant" |

> 一致性**不**包含正确性。见 §9.2。

---

## 9. 验证与边界

### 9.1 验证入口

第三方核验方法见 [`../verify/TESTING-zh.md`](../verify/TESTING-zh.md)。

### 9.2 基线的性质

一致性测试的基线与被验收对象**同源**。因此：

- 套件证明的是"**行为没有漂移、契约被满足**"，是变更检测器；
- **不证明"心理学结论正确"** —— 后者需要外部裁决；
- 由作者编写的断言**不构成独立第三方证据**。真正的验收证据来自评估方自行设计的测试。

---

## 10. 版本与兼容性

- 顶层快照键集的增删 **MUST** 提升主版本号（故 1.0.0 相对旧版由 23 / 15 键扩为 30 / 19 键）；
- 区间收窄 **MUST** 提升主版本号；
- 新增可选字段 / 新增事件词汇 / 新增可选扩展配置（§4.10、§4.11、§4.12、§4.13、§4.14）**MAY** 在次版本号内引入。
- 1.1.0 相对 1.0.0 的增量：新增 §4.12 过夜日结扩展视图与 §4.13 分层情感扩展视图、四个可选扩展入口（`sleep_to_next_day` / `day_state` / `emotion_layers` / `register_emotion`）、`day_rollover` 事件类型，并修正 `process_event` / `snapshot` 的签名描述；默认快照键集（主 30 / 未成年 19）不变。
- 1.3.1 校正主引擎和未成年变体的 `dynamic_viscosity` 初值及闭区间，使其与参考核心一致。快照键集和运行行为保持原样。
- 1.3.0 相对 1.2.0 的增量：§4.14 增加按情境选择的可选配置，支持逐通道版本化曲线、标量变化率和余效；默认快照键集和原持续状态行为不变。
- 1.2.0 相对 1.1.0 的增量：新增 §4.14 持续状态扩展视图、四个可选扩展入口（`start_sustained` / `update_sustained` / `end_sustained` / `sustained_state`）、三个事件类型（`sustained_start` / `sustained_update` / `sustained_end`），并在 `snapshot` 签名中增加 `include_sustained`；默认快照键集（主 30 / 未成年 19）不变。

---

## 11. 许可与联系

- 本规范文本可自由引用，须注明出处。
- 本规范**不授予**对任何实现的许可。引擎内核属授权交付物。
- 国际 / 全球：[ai@nohnlins.com](mailto:ai@nohnlins.com)　·　中国：[lin@secondai.top](mailto:lin@secondai.top)

*Copyright © NOHN AI TECHNOLOGY PTE. LTD.*
