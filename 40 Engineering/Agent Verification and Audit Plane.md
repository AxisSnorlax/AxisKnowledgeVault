---
type: engineering-standard
status: working-thesis
date: 2026-10-08
topic: agent-verification-audit
tags:
  - agent
  - verification
  - audit
  - evidence
  - governance
---

# Agent Verification and Audit Plane

## 核心命题

Agent 的**安全执行**与**正确完成**是两个不同问题。

- Permission / Sandbox / Capability Policy 回答：这个动作能不能做。
- Verification / Audit 回答：这个动作是否真的完成、结果是否正确、证据是否充分。

因此 Verification 不应只是 Agent Runtime 的一个布尔字段，而应逐渐形成独立 Plane。

## 推荐模型

Task / Intent → Capability / Permission Policy → Execution → Candidate Result → Independent Verification Plane → Verified Result → PASS / REJECTED / NEEDS_VALIDATION

Independent Verification Plane 包括：Adversarial Reviewer、Deterministic Validator、Build/Test/Static Analysis、Runtime/UI/Hardware Check、Evidence Collection。

## 为什么要独立

“Agent 说完成了”不能成为完成真源。即使 Agent 没有越权，也可能漏掉范围、错误理解需求、产生表面通过但实际无效的修改、忽略失败日志、对自己的结论产生确认偏差，或在不同 Harness/Model 下表现不一致。

因此执行者与验证者最好在角色、上下文和工具权限上保持一定隔离。

## Independent Reviewer

独立 Reviewer 的目标不是重复执行，而是主动寻找反例：

- 是否存在遗漏路径？
- 是否有测试未覆盖？
- 是否有边界条件失败？
- 是否有证据与结论不一致？
- 是否有新的回归？
- 是否只修改了表面症状？

Reviewer 的输出应是候选意见，不直接等价于 PASS。

## Deterministic Verification

最终 PASS 应绑定可重复证据，例如 Build exit code、Unit/Integration/E2E、Static Analysis、Security Scan、Runtime Smoke、UIA/Visual Regression、Performance Benchmark、Protocol/Database/Hardware Validator、Hash/Signature/Artifact Integrity。

对工业系统，真实硬件门禁仍应独立保留。

## Evidence Contract

建议 Verification Result 至少包含 verificationId、runId、candidateRunId、producer、reviewer、verificationKind、sourceRevision、artifactIds、evidenceDigest、counterexamples、deterministicChecks、verdict、timestamp。

## 与 Deterministic Runtime 的关系

[[Deterministic Agent Runtime]] 定义不可越过的执行边界；本页定义结果如何被独立确认。

Deterministic Runtime 控制 what may happen；Verification Plane 证明 what actually happened and whether it is correct。二者都不应由 Prompt 替代。

## 对 AxisAgent 的映射

建议后续审计：

- Verification 是否与 Agent 文本总结解耦；
- Reviewer 是否能访问原始 Evidence 而不是只看摘要；
- PASS 是否必须依赖确定性门禁；
- Retry 是否关联原 Verification；
- Artifact / Log / Screenshot 是否可追溯；
- 高风险操作是否需要第二验证来源；
- UI / Browser / Computer Use 是否同时保留结构化状态和视觉证据。

## 当前来源

该长期判断由 [[Deterministic Agent Runtime]]、2026-09 的 Durable Run / Evidence Lineage 连续观察，以及 2026-10-08 的 cloudflare/security-audit-skill 信号共同支持。

关联：[[Agent]] · [[AxisAgent]] · [[GitHub Trending — 2026-10-08]]

## 2026-10-09：Coverage 与 No-findings 边界

openai/codex-security 与 2026-10-08 的 Cloudflare security audit skill 形成连续证据：Verification Plane 不能只记录“发现了什么”，还必须记录**检查了什么、没有检查什么，以及证据覆盖范围**。

建议 Verification Result 继续增加：scope、coverage、coverageGaps、sourceRevision、findingStatus、severity、evidenceArtifacts、sarifArtifact、threatModelRef。

关键原则：**No findings ≠ Safe；No findings ≠ PASS。**

安全扫描无发现，只能说明在当前 scope、工具、模型与 coverage 下未发现问题。最终 PASS 仍需结合 Build/Test、静态分析、运行时验证、权限边界和必要的人工/独立检查。

参见：[[GitHub Trending — 2026-10-09]] · [[Deterministic Agent Runtime]]

## 2026-10-12：Verification Receipt 与语义真实性

近期 Memory/Agent 项目开始强调 signed receipt、independent judging 和可重算 Artifact。对 Verification Plane 的补充原则是：

- receipt 证明某次检查发生过、输入/输出未被篡改或某主体签署过；
- deterministic check 证明某个明确 invariant 是否满足；
- independent reviewer 降低单一执行者确认偏差；
- **以上任何一项单独存在，都不能自动证明复杂语义结论正确。**

高价值 PASS 应组合 Source Revision + Deterministic Check + Evidence Artifact + Coverage + Reviewer/Verifier，并保留 unresolved / conflict / needs-validation 状态。

参见：[[GitHub Trending — 2026-10-12]] · [[Agent Memory and Knowledge Lifecycle]]

## 2026-10-15：Judge Independence 与 Evidence Sufficiency

`ifixai-ai/iFixAi` 进一步确认：Verification 需要区分被测对象、Judge 与最终确定性门禁。

建议 Verification Result 增加：

- `fixtureRevision`
- `judgeProvider`
- `judgeModel`
- `judgeIndependence`
- `coverage` / `coverageGaps`
- `insufficientEvidence`
- `evidenceArtifacts[]`

关键原则：

- Self-judged 结果与 Independent Judge 结果必须显式区分；
- `insufficient_evidence` 应作为正式状态，不应强迫输出 PASS/FAIL；
- 模型评分只能作为证据的一部分，不能覆盖 Build/Test/E2E、静态分析、Runtime Sandbox、UIA/Hardware Gate 等确定性结果；
- Fixture、Source Revision、Judge 配置与原始 Evidence 必须可追溯，否则不同运行之间无法比较。

参见：[[GitHub Trending — 2026-10-15]] · [[Deterministic Agent Runtime]]

<!-- trend-watch:2026-10-22-graph-evidence:begin -->
## 2026-10-22：图关系来源与提取覆盖

[Graphify README](https://github.com/Graphify-Labs/graphify) 对显式提取与解析推断关系的区分，以及 [v0.9.93](https://github.com/Graphify-Labs/graphify/releases/tag/v0.9.93) 的提取器/缓存修复，为证据合同提供新样本。以下是 Axis 工作假设，本轮未运行该工具。

- 关系证据保留来源位置、源码版本、提取器/schema 版本及产生方式；静态解析和实际运行观测分别标记。
- `EXTRACTED` 不代表完整语义覆盖，`INFERRED` 不必然代表模型猜测；必须记录实际生成机制及未覆盖范围。
- 提取失败、文件只读了一部分、引用无法解析时保留缺口，不能把“未找到关系”直接解释成“关系不存在”。
- 验收仍回到源码、构建或运行证据，图是可重建的查询与追溯层。

参见：[[30 Intelligence/GitHub/Daily/2026-10-22|GitHub Trending — 2026-10-22]] · [[Agent Memory and Knowledge Lifecycle]] · [[AxisAgent]]
<!-- trend-watch:2026-10-22-graph-evidence:end -->

<!-- trend-watch:2026-10-31-browser-observation:begin -->
## 2026-10-31：浏览器观测后端与渲染证据

[Lightpanda 当前 README](https://github.com/lightpanda-io/browser) 区分无图形渲染引擎的自动化能力与文本型 PNG/PDF 输出；[1.0.2 发行说明](https://github.com/lightpanda-io/browser/releases/tag/1.0.2) 列出坐标、事件与协议行为修复。以下为 Axis 的设计推论，本轮未运行该浏览器。

- 验证记录包含观测引擎及版本、平台、渲染模式、目标页面/输入版本与已覆盖行为。
- DOM/文本内容正确不自动证明视觉布局正确；文本型图片不能当作完整图形渲染的截图。
- 协议连接成功与网页行为兼容分开；需要真实布局、输入命中或字体表现的检查，使用具备相应能力的后端并保留结果。
- 无法提供所需观测时记录 coverage gap 或 insufficient evidence，不能以替代格式生成成功给出视觉 PASS。

参见：[[30 Intelligence/GitHub/Daily/2026-10-31|GitHub Trending — 2026-10-31]] · [[AxisAgent]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-10-31-browser-observation:end -->

<!-- trend-watch:2026-11-04-desktop-action-receipts:begin -->
## 2026-11-04：桌面快照身份与动作送达回执

[agent-desktop README](https://github.com/vercel-labs/agent-desktop) 的快照限定引用与 [JSON 合同](https://agent-browser.dev/desktop/json-output) 为已有结果不确定状态提供具体样本：命令成功可携带未验证送达，快照成功也可能不完整。本轮未运行该工具。

对 [[AxisAgent]] 的新增合同建议：

- 观察记录关联 `snapshotId`、目标应用/窗口身份、完整性与截断范围；失效或歧义引用重新观察后再解析。
- 动作回执分别保存 `delivery`、`retrySafety`、实际读回状态和 `verificationScope`；请求回显不当作观测证据。
- 送达后的等待失败保留原动作送达事实；效果未知时先读回，不盲目重复可能已经产生副作用的动作。
- 观察缺口和未验证送达不能直接提升为业务 PASS，即使工具退出码为零。

参见：[[30 Intelligence/GitHub/Daily/2026-11-04|GitHub Trending — 2026-11-04]] · [[Professional Software Agent Surface]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-11-04-desktop-action-receipts:end -->

<!-- trend-watch:2026-11-22-proxy-error-provenance:begin -->
## 2026-11-22：代理错误来源与超时阶段

[RTK 1.2.1](https://github.com/rtk-ai/rtk/releases/tag/v1.2.1) 收录的[迟到错误修复](https://github.com/rtk-ai/rtk/commit/638d99888f2eb5c67ff4e145bbdf03258b0f6620) 提供具体样本：流式请求收到较晚的上游错误时，错误体读取预算若仍从原请求开始计时，就可能立即耗尽，将真正的上游状态掩盖为通用 502。修复调整了错误回答到达后的读取预算，本轮未独立实测。

对 [[AxisAgent]] 的增量证据合同建议：

- 区分连接、等待响应、成功流传输和错误体读取阶段；记录预算所属阶段、尝试次数及实际终止原因，不仅记录一个“timeout”。
- 同时保留已知的上游状态、代理生成的状态、错误体是否完整及原始证据引用；错误体未读全不应抹掉已经观察到的来源和状态。
- 回复开始、流片段到达、流正常结束与业务验证分别判定；结果不完整或执行效果未知时保留原调用身份，再按幂等条件判断重试。

这些是本知识库提出的合同字段与处理原则，不代表所有网络阶段应共享同一时限，也不把代理修复当作端到端任务已成功的证明。

参见：[[30 Intelligence/GitHub/Daily/2026-11-22|GitHub Trending — 2026-11-22]] · [[Deterministic Agent Runtime]] · [[Professional Software Agent Surface]]
<!-- trend-watch:2026-11-22-proxy-error-provenance:end -->

<!-- trend-watch:2026-11-28-retrieval-window-coverage:begin -->
## 2026-11-28：时间窗口筛选与分页覆盖

[last30days v4.8.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.8.0) 收录的[掘金源 #1642](https://github.com/mvanhorn/last30days-skill/pull/1642) 采用有界分页后本地筛选日期，并区分来源错误与空结果。它为已有 coverage 原则提供了时间窗口检索的具体样本；本轮未运行该采集器。

以下是对 [[AxisAgent]] 的增量合同建议，不是上游已实现的字段或独立漏检测量：

- 分开记录请求窗口、返回条目的时间范围和整个窗口的覆盖状态；每条结果合规不代表检索穷尽。
- 记录来源／查询身份、分页或时间预算、实际取得页数、停止原因、部分失败和去重范围；预算耗尽或后续页失败时保留已获得证据，同时标明覆盖限制。
- 只有可核验的跨页排序契约，才允许用“当前页全旧”证明后续页均在窗口外。不能仅凭 newest 选项或页内排序推断跨页单调性。
- 来源未启用、首请求失败、成功但零匹配、取得部分结果分别表达；不把未执行或失败的检索归为“窗口内没有新证据”。

参见：[[30 Intelligence/GitHub/Daily/2026-11-28|GitHub Trending — 2026-11-28]] · [[Agent Memory and Knowledge Lifecycle]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-11-28-retrieval-window-coverage:end -->

<!-- trend-watch:2026-12-01-raw-byte-evidence:begin -->
## 2026-12-01：原始字节与展示输出的证据关联

[RTK v1.3.0](https://github.com/rtk-ai/rtk/releases/tag/v1.3.0) 收录 Git blob 输出保真修复。[报告 #4823](https://github.com/rtk-ai/rtk/issues/4823) 展示旧路径在相同内容采用不同对象写法时，可能追加换行并改写非 UTF-8 字节。这是上游报告与发行说明，本轮没有独立复现。

对 [[AxisAgent]] 的增量证据合同建议：

- 按实际对象类型与消费者要求选择原始字节或可转换文本路径，不能仅按参数形状猜测内容类型。
- 原始证据保留对象身份、字节长度、摘要、输出流与退出状态；摘要计算在有损解码、换行正规化和展示格式化之前完成。
- 展示结果关联原始证据及转换版本，标记编码、替换、裁剪和摘要等处理；供模型阅读的精简输出不覆盖可用于校验的原件。
- 字节相等、文本等价和业务正确分别判定；需要精确文件内容的验证必须回到原始字节，不能从“可读且相似”推导通过。

这补充现有 evidenceDigest 与覆盖模型，具体保留范围仍遵守数据权限和保密要求，不要求无差别记录所有输出。

参见：[[30 Intelligence/GitHub/Daily/2026-12-01|GitHub Trending — 2026-12-01]] · [[Professional Software Agent Surface]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-12-01-raw-byte-evidence:end -->

<!-- trend-watch:2026-12-03-historical-evidence-revision:begin -->
## 2026-12-03：历史截止日期与证据修订身份

[last30days v4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0) 收录的 [#1744](https://github.com/mvanhorn/last30days-skill/pull/1744) 修复历史卡片引用截止日之后发布内容的问题，并处理截止日后编辑的评论和现时统计值。本轮只核查公开说明，未运行采集器。

对 [[AxisAgent]] 的增量证据合同建议：

- 分别记录事件时间、发布时间、修订／编辑时间、采集时间和报告 cutoff，保留时区与时间精度；卡片展示日期不能覆盖实际证据时间。
- 历史查询使用截止日期前可归属的证据版本。只有当前修订而无法还原历史内容时，记录缺口或明确标为现时信息，不用原始创建日期掩盖后来修改。
- 当前开放数量、当前 README 与历史发行／合并记录分别展示，避免把现时统计解释成历史快照。
- 分页和端点失败继续保留覆盖限制；本次未取得历史证据不等于当时没有事件，也不授权用今天的数据回填。

这补充时间窗口覆盖与 sourceRevision 模型：条目落在窗口内、采集范围完整、内容版本属于该时间点，是三个独立条件。

参见：[[30 Intelligence/GitHub/Daily/2026-12-03|GitHub Trending — 2026-12-03]] · [[Agent Memory and Knowledge Lifecycle]] · [[Professional Software Agent Surface]]
<!-- trend-watch:2026-12-03-historical-evidence-revision:end -->

<!-- trend-watch:2026-12-04-source-item-attribution:begin -->
## 2026-12-04：同 URL 聚类与来源条目身份

[last30days v4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0) 收录的 [#1719](https://github.com/mvanhorn/last30days-skill/pull/1719) 修复同 URL 不同投稿融合后，摘要来自另一投稿、标题和指标却仍属主投稿的错配。本轮未独立复测。

对 [[AxisAgent]] 的增量证据合同建议：

- 分开记录候选目标 URL、来源平台、来源条目身份和证据版本；URL 相同只说明可以关联，不能证明内容或指标同源。
- 标题、摘要、字幕、时间和指标保留字段级来源，形成可追溯的一组证据；不因另一条内容更长就静默替换主条目的证据。
- 区分同一条目的重复采集补充与不同投稿的聚类；跨条目综合应显式列出来源，不能伪装成单条原始记录。
- 验收覆盖不同到达顺序、主条目变更和后续 enrichment；排序改变不应使证据归属漂移。

这补充 sourceRevision 与历史 cutoff 模型：时间版本正确之外，还需要证明展示字段属于所声称的来源条目。

参见：[[30 Intelligence/GitHub/Daily/2026-12-04|GitHub Trending — 2026-12-04]] · [[Agent Memory and Knowledge Lifecycle]] · [[Professional Software Agent Surface]]
<!-- trend-watch:2026-12-04-source-item-attribution:end -->

<!-- trend-watch:2026-12-06-audit-read-pagination:begin -->
## 2026-12-06：审计读取副作用与稳定分页边界

[Infisical v0.167.23](https://github.com/Infisical/infisical/releases/tag/v0.167.23) 收录的 [#10182](https://github.com/Infisical/infisical/pull/10182) 为每次 MCP 审计读取记录查看事件，并返回查询时间范围，要求后续页复用结束时间。本轮未连接真实项目或独立复测。

对 [[AxisAgent]] 的增量证据合同建议：

- 不假定观察无副作用；区分业务事件、查询行为本身生成的事件与采集元数据，同时保留原始审计关联。
- 同一次遍历固定项目、过滤条件、起止时间及排序规则，记录稳定事件 ID 和分页位置；不在每页重新采用移动的“现在”。
- 固定上界不等于事务快照。迟到写入、同时间戳排序和删除仍应有明确一致性机制；不能仅凭最后一页为空宣称所有历史事件已完整覆盖。
- 读取结果保留权限／类型／套餐拒绝和其他失败原因，不归类为无事件；日志不含 secret 值也不代表其元数据可以无条件扩散。

这是对时间窗口、历史版本与覆盖模型的补充，不将该项目的 offset 方案推广为所有审计系统的完整快照保证。

参见：[[30 Intelligence/GitHub/Daily/2026-12-06|GitHub Trending — 2026-12-06]] · [[Agent Capability Policy Enforcement]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-12-06-audit-read-pagination:end -->
