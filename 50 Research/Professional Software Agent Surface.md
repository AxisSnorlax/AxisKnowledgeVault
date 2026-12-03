---
type: research
status: active
topic: professional-software-agent-surface
updated: 2026-12-03
tags:
  - agent
  - mcp
  - skills
  - desktop
  - industrial-software
  - automation
---

# Professional Software Agent Surface

## 结论

连续观察 `unity-mcp`、`Unity-Technologies/skills`、`t8y2/dbx`、`pascalorg/editor`、`HakanSeven12/OpenCADStudio` 与 `iOfficeAI/OfficeCLI` 后，一个模式已经足够稳定：

> **专业软件不应把 Agent 逻辑直接耦合进 UI；更合理的是保留权威 Domain Core，再对外提供确定性 Automation Contract、受控 MCP/Tool Surface 与 Domain Skills。**

推荐模型：

```text
Professional Application
│
├── Domain Core                # 权威状态、业务规则、事务/撤销/审计
│
├── Automation Contract        # 版本化、可测试、客户端无关
│   ├── Stable object identity / path
│   ├── Typed / structured schema
│   ├── Atomic mutation / rollback
│   └── Validation / verification
│
├── CLI / RPC / SDK            # 确定性自动化入口
│
├── MCP / Tool Surface         # Agent 可发现能力
│   ├── Read
│   ├── Safe Write
│   └── High-risk Write
│
├── Domain Skills              # 如何正确使用专业能力
│   ├── Workflow
│   ├── Preconditions
│   └── Verification
│
└── Permission / Approval      # Runtime 强制，不依赖 Prompt
```

这不是行业正式标准，而是当前开源生态中连续出现的工程模式。

## 证据

### Unity

`Unity-Technologies/skills` 将专业软件工作流包装为官方 Domain Skills；此前 `unity-mcp` 则验证了“专业软件能力 → MCP Surface”。二者组合说明：**Skill 描述专业工作流，MCP/Tool 承担真实操作能力**。

### dbx

`t8y2/dbx` 将数据库客户端与 MCP Server 分离，并区分 read-only / safe-write / high-risk-write。它证明 Agent Surface 可以拥有独立生命周期和更细的写权限，而不是一个笼统的 `CanWrite`。

### Pascal Editor

`pascalorg/editor` 是 local-first 3D building editor。其 CLI 可启动本地 editor 与经过认证的 MCP 服务；公共 Agent Skills 与本地/托管 MCP 连接分开管理。Skills 会先检查实际 MCP tool schema，再决定可用参数，而不是假设仓库最新版能力一定存在。

值得吸收的点：

- Local / Hosted Agent Surface 分离；
- MCP 生命周期由连接器/插件统一管理，避免重复连接；
- Skill 在调用前检查真实 capability schema；
- 高层工作流与底层 scene tools 分离；
- 本地项目默认不需要上传云端。

### Open CAD Studio

`HakanSeven12/OpenCADStudio` 将 DWG/DXF 编辑、2D/3D 渲染、插件和自动化分开。桌面端同时提供：

- 一次性 CLI 转换；
- 持久 headless automation server；
- 基于 stdin/stdout 或本地 TCP 的 line-based JSON 自动化合同；
- `--mcp` 暴露当前桌面编辑器能力；
- Native Plugins 使用独立进程并通过版本化 Plugin API 通信。

这个设计尤其适合工业和工程软件：**先有稳定 Automation Contract，再将同一能力映射给 MCP，而不是让 MCP 成为唯一业务接口。**

### OfficeCLI：Deterministic Structured Contract

2026-09-16 C# Trending 的 `iOfficeAI/OfficeCLI` 为这一模型增加了非常具体的工程证据。它将 Word / Excel / PowerPoint 暴露为结构化 Agent Surface，而不是让 Agent 操纵 Office UI。

最值得吸收的模式：

#### Stable Identity / Path

文档对象使用稳定结构路径，例如 slide / shape / paragraph / worksheet 等层级，而不是让模型依赖屏幕位置、自然语言名称或易漂移索引解释。

对 Axis：

- Station / Device / Channel / Task / Protocol Field / Calibration Step 都应拥有稳定 Domain ID；
- UI Row Index、Tab 序号、像素坐标不能成为 Agent 的业务身份系统。

#### Structured JSON Result

每个命令可返回结构化 JSON，避免 Agent 通过 regex 解析 CLI 人类文本。

对 Axis：Automation Contract 至少应有：

```text
Result
  ├── success / status
  ├── code
  ├── message
  ├── data
  ├── warnings[]
  ├── artifactIds[]
  ├── validation[]
  └── correlationId
```

人类可读文本可以存在，但不能替代机器合同。

#### Progressive Complexity

OfficeCLI 从普通 read/get/query，到结构化 document tree，再到 raw XML，形成逐层升级能力，而不是默认把最危险、最底层能力暴露给 Agent。

Axis 可采用类似层级：

```text
L1 Domain Read / Query
L2 Typed Domain Mutation
L3 Advanced / Expert Contract
L4 Raw / Escape Hatch           # 默认禁用或高风险权限
```

#### Atomic Mutation / Rollback

Batch 操作默认 atomic，任一失败可整体回滚；只有显式 best-effort 才允许部分成功。

工业/工程软件应优先采用同样原则：

- 多参数部署；
- 多字段协议变更；
- 配方/标定参数应用；
- 文档/配置批量修改；

不应在中途失败后留下无法解释的半完成状态。

#### Validate + Render / Observe

OfficeCLI 将 schema validation、issues、HTML/PNG render 等作为修改后的检查路径。这说明专业 Agent Surface 的 Verification 不一定只有单元测试，还可以包括“重新读取 / 渲染 / 观察结果”。

对 Axis：

```text
Execute
  ↓
Read-back / Domain Validate
  ↓
Render / UIA / Screenshot / Telemetry Observe（适用时）
  ↓
Independent Verification
  ↓
Commit Result
```

这与 [[Deterministic Agent Runtime]] 的 Verification Gate 一致。

#### MCP Is Adapter, Not Core

同一文档能力同时可经 CLI、Resident Pipe SDK、Batch 与 MCP 使用，进一步证明：

> **Domain Contract 应独立于 MCP。MCP 是 Agent Transport / Discovery Adapter，不应成为业务逻辑唯一入口。**

## 对 Axis 系列项目的长期建议

### [[AxisAgent]]

AxisAgent 应做通用编排器、权限/审批器和 Runtime，而不是把所有专业领域逻辑复制进 Agent Core。

它应能够消费：

- Domain Skills；
- MCP/Tool capability schema；
- Stable Domain Identity；
- Structured Result Schema；
- Version / Compatibility；
- Permission class；
- Transaction / rollback metadata；
- Verification evidence。

### [[AFSCADA]]

建议未来 AI Surface 分层：

```text
Read Telemetry / Query History        -> Read
Analyze / Recommend Config            -> No direct write
Apply low-risk configuration          -> Safe Write + permission
Hardware command / calibration action -> High-risk + explicit approval + audit
Raw DB / protocol escape hatch        -> Disabled by default / admin gate
```

真实硬件动作仍受现有硬件门禁和业务状态机约束，Agent 不得绕过。

多站点或多参数写入应优先提供 transactional / compensating rollback 语义，而不是让 Agent 自己逐条调用并猜测失败恢复。

### [[AxisProtocolStudio]]

适合优先暴露：

- Protocol parse / validate；
- Replay / simulator；
- Frame encode/decode；
- Field / schema stable identity；
- Export / analysis；
- Controlled send。

真实 Serial/TCP/UDP 写入应与只读分析分级，并保留用户授权、目标端点和审计证据。

对协议定义的结构化修改可以采用：

```text
Read Current Schema
  ↓
Prepare Typed Patch
  ↓
Validate
  ↓
Atomic Apply
  ↓
Encode/Decode Regression
  ↓
Commit / Rollback
```

### 其他专业桌面工具

UI 页面不应成为 Agent API。Agent 调用应该进入 Domain/Application contract，由同一业务规则服务于 UI、CLI、MCP 和自动化测试。

## 设计约束

1. **Domain Core 是第一真源。** MCP、CLI、Skill 都只是适配层。
2. **Automation Contract 应先于 MCP 稳定。** 这样同一能力可服务脚本、测试、CLI 与 Agent。
3. **Domain Object 必须有稳定身份。** 不使用 UI Index / Pixel / 自然语言显示名充当业务主键。
4. **机器结果必须结构化。** JSON / typed DTO / schema 优先，stdout 文本仅用于人类展示。
5. **权限按风险分级。** 至少区分 Read / Safe Write / High-risk Write / Raw Escape Hatch。
6. **批量写入优先原子化。** 无法原子化时必须有明确 compensating rollback 与 partial-result contract。
7. **高风险操作必须 Runtime 强制审批。** Prompt 中写“请确认”不算安全边界。
8. **Capability 必须可发现且可版本化。** Skill 不能假设源仓库中存在的字段已经部署到用户机器。
9. **UI 与 Agent Surface 生命周期解耦。** 必要时 Agent Surface 可独立运行或 headless。
10. **插件/扩展尽量隔离。** 不可信或可选扩展优先独立进程/沙箱，而不是直接注入主进程。
11. **结果必须可验证。** 写操作返回结构化 Result / Artifact / Diff / Audit，而不是只返回自然语言“完成”。
12. **写后必须支持 Read-back / Validate。** 有视觉或实时状态的领域再增加 Render / Observe / Telemetry Verification。
13. **底层 Escape Hatch 默认受限。** Raw SQL、Raw XML、直接文件/设备写入等不应与普通 Domain Tool 同权限。

## 不建议

- 每个页面直接调用 LLM；
- 把 Prompt 当业务规则；
- 把所有写操作放到一个万能 MCP Tool；
- Agent 绕过 Domain 状态机直接改数据库；
- Agent 用 UI Row Index / Pixel Coordinate 代替真实 Domain Identity；
- 默认暴露 Raw SQL / Raw Protocol / Raw Device 命令；
- 多步修改没有事务或失败恢复语义；
- 为了“支持 AI”在每个专业软件里各自复制完整 Agent Runtime；
- 把 UI automation 当作已有稳定业务 API 的替代品。

## 观察状态

该模式已经由多个不同领域项目连续验证，可作为 Axis 工业/工程软件的长期架构原则继续使用。2026-09-16 的 OfficeCLI 进一步把模式收敛到 **Stable Identity + Structured Contract + Atomic Mutation + Validation/Observation**。具体协议、权限粒度、事务模型和进程边界仍需按项目真实风险验证。

关联：[[Agent]] · [[MCP]] · [[Skills]] · [[Desktop UI]] · [[AFSCADA]] · [[AxisProtocolStudio]] · [[AxisAgent]] · [[Deterministic Agent Runtime]] · [[GitHub Trending — 2026-09-13]] · [[GitHub Trending — 2026-09-16]]

<!-- trend-watch:2026-10-18-uncertain-mutation:begin -->
## 2026-10-18：现场来源与写入不确定状态

[Konnect v0.13.0 发布说明](https://github.com/mixelpixx/Konnect/releases/tag/v0.13.0) 为已有读回与恢复模型补充具体样本：现场 IPC、已保存文件和 CLI 返回不是可互换的证据，操作可能已经产生副作用时应先检查现状。

Axis 的设计建议：

- Result 分别记录目标身份、读取来源和操作结果；至少区分确定未执行、确认已执行与结果不确定。
- 请求超时或连接断开时，不默认归类为无副作用失败；重试前核对现场版本、已完成步骤和幂等条件。
- 在线编辑器仍拥有文档时，不悄悄切到离线文件写入；能力不满足应明确拒绝或进入有范围的恢复流程。
- 证据来源不能确认时保留不确定状态，不能只凭工具返回成功给出领域验收结论。

以上是待验证的合同建议，不表示已在 Axis 产品中实现，也不把上游发布说明当作独立测试结果。

参见：[[30 Intelligence/GitHub/Daily/2026-10-18|GitHub Trending — 2026-10-18]] · [[Agent Verification and Audit Plane]] · AFSCADA · AxisProtocolStudio
<!-- trend-watch:2026-10-18-uncertain-mutation:end -->

<!-- trend-watch:2026-11-01-undo-coverage:begin -->
## 2026-11-01：撤销覆盖范围与恢复合同

[Unity 官方 Agent 插件 README](https://github.com/Unity-Technologies/unity-agent-plugin) 说明其可直接修改项目或通过 CLI 操作 Editor，同时注明并非每项修改都有编辑器日志或 Undo。这为既有事务与恢复原则补充了具体的能力缺口样本，本轮未运行插件。

对 [[AxisAgent]] 和专业软件的增量工作假设：

- 工具声明 `undoCoverage`、修改的持久化范围和适用的 `recoveryMethod`，未知范围保持未知。
- 执行前保留适用基线；执行后记录实际变更与恢复引用，不因入口位于 Editor 就假定自动进入撤销栈。
- 编辑器 Undo、Git/文件快照恢复和外部副作用补偿分别建模；恢复完成后仍需读回验证。
- 无法证明原子性或可撤销性时，不向调用方承诺整批恢复；沿用已有 partial-result 与结果不确定状态。

参见：[[30 Intelligence/GitHub/Daily/2026-11-01|GitHub Trending — 2026-11-01]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-01-undo-coverage:end -->

<!-- trend-watch:2026-11-11-derived-refresh-coverage:begin -->
## 2026-11-11：刷新覆盖范围与派生结果新鲜度

[ExcelMcp 2.6.12](https://github.com/sbroenne/mcp-server-excel/releases/tag/v2.6.12) 的修复说明提供具体反例：源查询刷新后，不同缓存的透视表汇总仍可能过期，需要逐个刷新报表。这里提炼为专业软件的设计约束，本轮未操作 Excel 或独立实测。

- 完成回执列出受影响的派生对象及各自结果；同源对象不意味着共用缓存或刷新进度。
- 分开记录源读取、刷新、重算、保存与读回验证；任何一步的成功都不自动证明其余步骤完成。
- 聚合结果保留失败、跳过和未验证对象，不能把部分成功折叠为整批完成。
- 交互阻塞记录已确认的对话框与当前状态；等待超时不自动回答提示、丢弃编辑或证明任务没有副作用。

这补充既有 Read-back 合同：应验证用户实际消费的报表／图表／派生视图，而不只验证源对象更新。

参见：[[30 Intelligence/GitHub/Daily/2026-11-11|GitHub Trending — 2026-11-11]] · [[AxisAgent]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-11-derived-refresh-coverage:end -->

<!-- trend-watch:2026-11-16-draft-commit-before-save:begin -->
## 2026-11-16：编辑草稿提交与保存前置条件

[Univer 1.5.0](https://github.com/dream-num/univer/releases/tag/v1.5.0) 的 Slides Pro 接口说明要求自定义保存先等待文本编辑提交成功；IME 仍在组词或草稿提交失败时返回 false。这为既有刷新／保存分层补充了输入阶段的具体样本，本轮未接入或独立实测该 SDK。

对 Axis 的设计推论：

- 分别表示编辑控件草稿、已提交领域模型与持久化版本；屏幕可见内容不自动成为可保存模型。
- 保存流程显式等待输入提交结果，失败或组词未结束时保留草稿及原因，不报告该草稿已保存。
- 读回验证关联本次提交的模型版本，覆盖中文组词期间保存、失焦提交失败及并发外部更新等情形。

这些是后续资格验证场景；接口来自商业扩展，不能将其能力归入默认开源核心或直接视为 WPF／WinUI 已有行为。

参见：[[30 Intelligence/GitHub/Daily/2026-11-16|GitHub Trending — 2026-11-16]] · [[AxisAgent]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-16-draft-commit-before-save:end -->

<!-- trend-watch:2026-11-21-numeric-transport-fidelity:begin -->
## 2026-11-21：数值序列化与显示／写回边界

[DBX #15153](https://github.com/t8y2/dbx/pull/15153) 已合并并列入 [v0.6.72](https://github.com/t8y2/dbx/releases/tag/v0.6.72)。原生 PostgreSQL 驱动把标量 `real` 转 JSON 时固定保留六位小数，令很小的非零数变成零；修复使用能往返回原始 `f32` 的十进制表示。这是结果解码层的保真问题，不仅是 UI 显示；上游提供前后对照，本轮未独立复测。

对 [[AxisAgent]] 及专业软件的增量设计建议：

- 分开记录原始类型／值、序列化表示与界面格式化；返回结构化 JSON 不自动证明精度未损失，校验应按原始类型的往返语义进行。
- 复制、导出和写回明确采用哪一层值；显示舍入不应静默进入领域参数或后续计算，精度限制需要可见。
- 编辑或导出 UPDATE 时，将选中字段、稳定行身份及来源版本与候选值共同核对，避免界面位置或格式化字符串成为写回依据。

这补充已有 Typed Contract 与 Read-back 原则，适用于数值敏感的协议、标定和数据库工具；具体字段和验证策略仍是研究建议，未修改任何业务数据或 .NET 实现。

参见：[[30 Intelligence/GitHub/Daily/2026-11-21|GitHub Trending — 2026-11-21]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-21-numeric-transport-fidelity:end -->

<!-- trend-watch:2026-11-25-preview-semantic-coverage:begin -->
## 2026-11-25：预览的语义覆盖范围

[DBX #15545](https://github.com/t8y2/dbx/pull/15545) 已合并并列入 [v0.6.74](https://github.com/t8y2/dbx/releases/tag/v0.6.74)。旧预览把 SET 表达式都作用于旧行，无法准确表示 MySQL 单表 UPDATE 中后续赋值读取前面更新值的行为；修复拒绝该类预览，但仍允许用户执行原语句。本轮未独立复测。

对 [[AxisAgent]] 和专业软件的增量设计建议：

- 预览回执关联操作摘要、来源版本、方言／引擎和模拟覆盖范围；能显示差异不自动证明模拟符合真实执行语义。
- 无法可靠模拟时显式返回不支持及原因，保留候选操作，不输出可能误导的前后值。预览不支持与操作被禁止分别表示，继续由独立权限和验证流程处理。
- 执行前重新核对预览所依赖的状态；执行后记录实际结果并读回验证，不把预测视图当作执行回执。

这补充已有数值保真和 Read-back 原则，字段与处理流程是研究建议，未修改业务数据库或 .NET 实现。

参见：[[30 Intelligence/GitHub/Daily/2026-11-25|GitHub Trending — 2026-11-25]] · [[Agent Verification and Audit Plane]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-11-25-preview-semantic-coverage:end -->

<!-- trend-watch:2026-12-03-structured-import-roundtrip:begin -->
## 2026-12-03：手写表达式与结构化编辑的往返边界

[DBX v0.6.77](https://github.com/t8y2/dbx/releases/tag/v0.6.77) 收录的 [#15448](https://github.com/t8y2/dbx/pull/15448) 仅把支持范围内的手写 WHERE 预填到空白规则区，保留已有规则和无法可靠转换的原文。本轮未独立复测。

对 [[AxisAgent]] 与专业软件的增量合同建议：

- 原始表达式、解析结果、编辑草稿和已提交模型分别保留；打开结构化界面或预填成功不自动改变权威状态。
- 声明可转换的语法子集、方言和类型条件；无法保证往返时返回不支持及原因，保留原文，不猜测或悄悄改写。
- 字面值保真、整句文本相等和领域结果等价分别验证；某个 SQLite 样例一致不能自动证明其他方言或隐式转换也等价。
- 已有人工规则不被自动导入覆盖；提交前重新核对来源版本与当前草稿，读回仍关联实际执行结果。

这补充已有预览覆盖和数值保真原则，将限制明确到“原文进入结构化编辑器”这一阶段；不扩大底层原始操作的权限。

参见：[[30 Intelligence/GitHub/Daily/2026-12-03|GitHub Trending — 2026-12-03]] · [[Agent Verification and Audit Plane]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-12-03-structured-import-roundtrip:end -->
