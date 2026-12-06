---
type: intelligence-index
topic: local-ai
status: active
tags:
  - github
  - local-ai
  - inference
---

# Local AI 趋势索引

## 关注方向

- 本地 LLM / VLM
- llama.cpp / GGUF / CUDA
- 本地语音：ASR / TTS / Voice Clone
- 本地 Agent Runtime
- Embedding / Rerank
- 模型管理与 Provider 抽象
- GPU 资源调度

## 重点观察

- 本地模型是否开始更多采用 Agent/Tool Calling 原生能力
- Windows 下 CUDA / DirectML / ONNX Runtime / llama.cpp 的实际工程表现
- 语音、视觉和桌面 Computer Use 的本地化程度
- 模型管理工具对多 Provider、多模型与配置迁移的支持

## 2026-09-11 变化

### AlexsJones/llmfit

Rust Daily Trending 约 **+247 stars/day**。它把本地模型选择从“看参数量猜能不能跑”推进到硬件画像与可验证推荐：

- 检测 CPU、RAM、GPU/VRAM 与后端；
- 结合参数量、上下文、量化格式估算内存和 tokens/s；
- 按 memory fit、estimated speed、quality、context 评分；
- 提供 JSON / REST API；
- 可通过真实 benchmark 覆盖估算值。

对 [[AxisAIManager]]：值得研究 `Hardware Profile → Model Fit → Estimated Performance → Measured Performance` 数据模型。尤其要显式区分 Estimate 与 Measurement，避免 UI 给出伪精确的性能结论。

### JustVugg/colibri

GitHub Daily Trending 约 **+130 stars/day**，总星约 27k。其核心实验方向是将 VRAM、RAM、NVMe 作为统一的模型权重层级，按 MoE Expert 路由热度进行缓存、预取和分层驻留。

值得关注的不是“超大模型能启动”这一宣传点，而是这些工程问题：

- RAM / VRAM / Storage Budget 统一规划；
- Expert / Weight Residency；
- Storage Bandwidth 对 decode 的影响；
- Prefix/KV reuse；
- 真实吞吐、TTFT、内存、质量共同验证。

对 [[AxisAIManager]]：这属于实验性运行时研究，不应替换当前 llama.cpp 主路径。可以先吸收其硬件诊断与 Memory Tier 思路；只有在目标 Windows GPU 上真实 Benchmark 后才考虑额外 Runtime Adapter。

## 2026-09-12 变化

### AlexsJones/llmfit 加速

Rust Daily Trending 约 **+482 stars/day**，相比昨日知识库记录的 +247/day 明显加速。更重要的是其“真实测量覆盖估算”的闭环已经成为正式能力：

```text
Detect Hardware
  ↓
Estimate Fit / Speed / Memory
  ↓
Launch Benchmark
  ↓
Measure TPS / TTFT / Memory
  ↓
Replace or Calibrate Estimate
  ↓
Persist / Share Result
```

这进一步支持 [[AxisAIManager]] 不应只做静态 Model Catalog。建议未来的数据合同至少区分：

- `EstimatedMemoryBytes`
- `EstimatedTokensPerSecond`
- `MeasuredPeakVramBytes`
- `MeasuredPeakRamBytes`
- `MeasuredTokensPerSecond`
- `MeasuredTimeToFirstToken`
- `BenchmarkRuntime`
- `BenchmarkModelHash`
- `BenchmarkTimestamp`
- `HardwareProfileId`

并保留 benchmark provenance，避免不同 Runtime / Driver / Context / Quantization 的测量结果被误当成可直接比较。

今天没有发现足以替代 llama.cpp 主路径的新 Windows Local AI Runtime。`llmfit` 的价值仍然在 **Capacity Planning + Measurement Feedback**，不是成为推理网关。

## 2026-09-14 变化

### debpalash/VoiceStudio

GitHub Trending 约 **+2,546 stars/day**。它将本地 AI 桌面控制面从单一 LLM/Embedding 扩展到多模态 Engine Registry：

- 16 个 TTS Engine、11 个 ASR Engine；
- 大规模 Model Catalogue；
- CUDA / MPS / MLX / ROCm / CPU；
- GPU Auto-Detect 与 Remote Worker；
- OpenAI-compatible Audio API；
- MCP Server 与 Agent Skills；
- Diagnostics、Health 与本地数据存储；
- 桌面壳与后端 Engine/Worker 控制面解耦。

对 [[AxisAIManager]] 的价值不是复制其产品范围，而是验证一个更通用的控制面抽象：

```text
Capability
  ↓
Engine Adapter
  ↓
Model
  ↓
Device / Backend
  ↓
Health / Availability
  ↓
Route / Local Endpoint
```

如果未来进入语音/VLM/图像能力，应优先复用统一 Engine Registry，而不是为 TTS、ASR、VLM 各自建立不兼容的生命周期管理器。

另一个重要提醒：应用许可证与模型权重许可证是两件事。Model / Engine Catalog 应保留独立 `source / license / redistribution / commercial-use` 元数据。

### JustVugg/colibri 再次加速

今日 GitHub Trending 约 **+960 stars/day**，相比知识库 2026-09-11 记录的约 +130/day 已出现数量级加速。其近期工程重点进一步强化：

- `plan`：检查 VRAM / RAM / Disk placement；
- `doctor`：只读 readiness / preflight；
- `tune`：在当前机器上测量并保存最快安全 profile；
- Storage I/O 被视为 inference engine 的一部分；
- 支持 CPU/CUDA/Metal/NUMA 异构执行以及 partial/full expert residency。

这说明超大本地模型的 Hardware Profile 不应只包含 CPU / RAM / GPU / VRAM，还应逐步研究：

- Storage Tier；
- Sequential / Random Read Bandwidth；
- Model Placement；
- Weight / Expert Residency Budget；
- Runtime Tune Profile；
- Measurement Provenance。

边界不变：`colibri` 仍然只是 Runtime Research Candidate，目前没有足够证据替换 llama.cpp 主路径。

## 2026-09-15 变化

### JustVugg/colibri 继续强烈加速

今日 GitHub Trending 约 **+2,233 stars/day**，相比 2026-09-14 记录的约 +960/day 再次大幅上升。

今天更值得沉淀的不是 Star，而是其工程验证原则已经非常明确：

- VRAM / RAM / NVMe 是同一个 placement hierarchy；
- fast-memory 不足只能影响速度，不能静默改变模型语义；
- routing history、prefetch、multi-SSD、CPU/GPU overlap、speculation 等优化都只是 hypothesis；
- 必须通过端到端 A/B 证明收益；
- benchmark 要同时记录 throughput、TTFT、memory、bytes read、cache state 与 quality/correctness；
- 推荐保留 hardware、commit、model/container、exact command、prompt 与 raw logs，且一次只改变一个变量。

这进一步把 [[AxisAIManager]] 的 Benchmark Provenance 从“记录结果”提升为“记录可复现实验条件”。建议候选字段继续增加：

- Runtime Commit / Version；
- Exact Launch Arguments；
- Cache State；
- Storage Device / Bandwidth；
- Model Placement；
- Prompt / Workload Profile；
- Quality / Correctness Check；
- Raw Log / Artifact Reference；
- Changed Variable / Baseline Run。

长期原则：**Microbenchmark 不能替代端到端资格；性能优化不能以静默降低模型语义、精度或验证质量为代价。**

边界仍然不变：这只是 Runtime Research Candidate，没有足够证据让 AxisAIManager 替换 llama.cpp 主路径。

## 当前结论

本地 AI 管理层正在从“进程启动 + 模型列表”逐步走向两层统一控制面：

```text
Hardware Profile
  ↓
Fit / Capacity / Storage Planning
  ↓
Model + Quantization + Context Recommendation
  ↓
Runtime / Engine Launch
  ↓
Measured TPS / TTFT / VRAM / RAM / Storage
  ↓
Reproducible Benchmark Provenance
  ↓
Feedback to Recommendation
```

以及：

```text
Capability (chat/embed/vision/tts/asr/image)
  ↓
Engine Adapter
  ↓
Model
  ↓
Device / Backend
  ↓
Health / Route / Local Endpoint
```

2026-09-14 的 `VoiceStudio` 与 2026-09-15 持续加速的 `colibri` 分别增强了 **Multi-modal Engine Control Plane** 和 **Storage-aware / Evidence-based Capacity Planning** 两个方向。对 Axis 的价值高于继续增加更多静态模型白名单，但都必须先作为研究候选，不应污染当前实现事实。

参见：[[GitHub Trending — 2026-09-11]] · [[GitHub Trending — 2026-09-12]] · [[GitHub Trending — 2026-09-14]] · [[GitHub Trending — 2026-09-15]]

关联：[[Agent]] · [[DotNet]] · [[AxisAgent]] · [[AxisAIManager]]


## 2026-09-29 变化

今天新增两个 Windows/.NET Local-AI 研究候选：

### Microsoft Foundry Local

Microsoft 的 Windows AI 文档已经形成 C#/.NET 本地模型调用路径，并可用于 WinUI 3、WPF 或其他 .NET host。对 [[AxisAIManager]]，应将其加入与 llama.cpp / Ollama / ONNX Runtime 的同机 Benchmark，而不是按文档或品牌判断优劣。

建议统一比较：

- Cold Start；
- TTFT；
- tokens/s；
- VRAM / RAM；
- 模型下载与缓存；
- GPU / NPU 适配；
- API 稳定性；
- 部署与 NativeAOT 兼容性。

### RetroDownfall.Arcanum

`Retro-Downfall/RetroDownfall.Arcanum` 使用 .NET 10、NativeAOT、Microsoft.Extensions.AI、SQLCipher、Avalonia 与 MCP，采用 long-lived host + thin client，并提供 OpenAI-compatible façade 与加密本地状态。

值得借鉴的是 Host/Runtime 与 UI 解耦、统一 Provider façade、加密状态和 NativeAOT 发布模式；当前仍是 beta，应保持 Research Candidate 身份。

参见：[[GitHub Trending — 2026-09-29]] · [[DotNet]] · [[Agent]]

## 2026-10-15 变化

`ARahim3/DigUp` 提供一个值得研究的 Local-first 多模态桌面检索样本：文本、图片、音频、视频进入统一检索空间，结果可定位到 PDF 页、视频时间点、音频片段与代码位置。

对 [[AxisAgent]] / [[AxisKnowledgeVault]] 的长期借鉴：

- 检索结果应携带稳定源位置，如 `FileId + Page/TimeRange/CodeSpan`；
- 索引应记录 `SourceDigest` 与 `ModelVersion`，便于重建和比较；
- Exact/FTS 与 Vector/Graph 应协作，而不是让向量索引成为事实真源；
- 代码、密钥、构建产物和临时文件需要独立权限/过滤策略；
- 结果必须保留 Citation / Open-at-source 能力。

平台复核（2026-10-15）：[官方 v0.7.0-beta.1 发布页](https://github.com/ARahim3/DigUp/releases/tag/v0.7.0-beta.1) 已提供 Windows 10/11 x64 与 Linux beta，因此应从 macOS 架构观察升级为 Windows 实机研究候选。原有稳定源位置、模型版本、混合检索与可重建索引判断继续保留。

边界：它是应用级 beta，不是 WinUI/.NET SDK；Windows/Linux 壳使用 Tauri。官方支持声明不等于本机性能或兼容性验收，本轮未安装或实测，仍需对目标硬件上的检索质量、资源占用和 Open-at-source 能力做验证。

参见：[[GitHub Trending — 2026-10-15]] · [[Agent Memory and Knowledge Lifecycle]]

<!-- trend-watch:2026-10-17-native-control-plane:begin -->
## 2026-10-17：Windows 原生控制面与启动合同

[ggml-org/Llama-Windows](https://github.com/ggml-org/Llama-Windows) 提供 WinUI 管理独立推理进程的具体样本；本次同时复核了其已发布的 [v0.12.0](https://github.com/ggml-org/Llama-Windows/releases/tag/v0.12.0)，不将它写成今天的新发布。

对 [[AxisAIManager]] 的新增设计建议：桌面应用版本、推理 Runtime 版本、模型文件身份和设备配置分别记录；UI 保存值与实际启动参数需要可核对。共享模型缓存不应令不同 Runtime 的生命周期、凭据和权限混在一起。

这增强已有控制面模型，不代表项目已通过本机性能或安全验收。Magnitude 的调优方向沿用 9 月 30 日记录，不重复晋升。具体启动参数约束见 [[Agent Capability Policy Enforcement]]。

参见：[[30 Intelligence/GitHub/Daily/2026-10-17|GitHub Trending — 2026-10-17]] · [[AxisAgent]]
<!-- trend-watch:2026-10-17-native-control-plane:end -->

<!-- trend-watch:2026-10-24-audio-contract:begin -->
## 2026-10-24：语音生成与播放的格式合同

[VoxCPM 2.0.3](https://github.com/OpenBMB/VoxCPM/releases/tag/2.0.3) 的设备选择和流式解码记录，与 [STranslate v2.0.10](https://github.com/STranslate/STranslate/releases/tag/v2.0.10) 的显式音频格式、PCM 描述及取消参数，提供了生成端和播放端两个样本。它们都是本次复核的既有版本，并非今日发布。

对 [[AxisAIManager]] 的增量设计假设：在既有 Engine Registry 上补充音频编码、采样率、声道、PCM 样本表示，以及流结束、取消和错误状态；设备/模型/引擎身份与这些字段一起记录。验收分别观察首个音频块延迟、连续播放、取消后是否残留旧音频，以及完整生成速度。

本轮未在 Windows 实测 VoxCPM；项目自报 RTF 不写成独立测量。此处扩展研究合同，不改变既有推理主路径。

参见：[[30 Intelligence/GitHub/Daily/2026-10-24|GitHub Trending — 2026-10-24]] · [[AxisAgent]]
<!-- trend-watch:2026-10-24-audio-contract:end -->

<!-- trend-watch:2026-10-26-engine-readiness:begin -->
## 2026-10-26：引擎交付状态与测量范围

[VoiceStudio 的 OmniVoice GGUF 文档](https://github.com/debpalash/VoiceStudio/blob/main/docs/engines/omnivoice-gguf.md) 明确区分源码可构建的原生后端与尚未携带该二进制的桌面安装包，并说明首次权重下载及子进程 GPU 计数的诊断差异。该证据来自当前文档，本轮未构建或实测。

对 [[AxisAIManager]] 的增量设计建议：Engine Registry 分别记录文档能力、平台制品与摘要、模型权重就绪、实际启动及测量资格；不可用时返回缺失原因。基准记录标明进程/设备覆盖范围，并将首次下载、模型加载与稳态生成分开计时。不能从主进程低占用推断整个引擎低占用。

这补充已有的 Engine/Model/Device 模型，不改变当前推理主路径。参见：[[30 Intelligence/GitHub/Daily/2026-10-26|GitHub Trending — 2026-10-26]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-10-26-engine-readiness:end -->

<!-- trend-watch:2026-11-03-resolved-modalities:begin -->
## 2026-11-03：多模态制品组合与实际启用能力

[FreeToken v0.2.1](https://github.com/FlashML-org/FreeToken/releases/tag/v0.2.1) 对 GGUF 图像输入的说明提供具体样本：需要匹配的 mmproj，缺失或选择有歧义时按纯文本服务；架构、模板和转换路径也会限制视觉支持。本轮未运行该引擎。

对 [[AxisAIManager]] 的增量工作假设：除主模型身份外，记录配套投影文件摘要、模板与 Runtime 版本、实际启用模态及降级原因。加载成功只证明当前加载路径成立；请求需要图片输入时，应确认视觉路径可用并以相应样例验证，不能将纯文本回退计为多模态成功。

该模型补充现有 Engine/Model/Device 与就绪状态合同，不改变当前推理主路径。参见：[[30 Intelligence/GitHub/Daily/2026-11-03|GitHub Trending — 2026-11-03]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-03-resolved-modalities:end -->

<!-- trend-watch:2026-11-20-concurrent-device-allocation:begin -->
## 2026-11-20：并发媒体与 AI 负载的设备分配

[Transub Player v1.8.0](https://github.com/dlsandy/Transub-Player/releases/tag/v1.8.0) 将识别 GPU 选择与播放硬解分开，并针对 HandBrake QSV 与 Whisper Vulkan 并发记录设备选择及线程限制调整。[Issue #19](https://github.com/dlsandy/Transub-Player/issues/19) 的报告者反馈，在其 Arc A380／RTX 5060 环境中，1.7.2 后崩溃消失但仍有 CPU 占用问题。这是特定用户环境反馈，本轮未独立复现，也不推导所有 Intel 或双显卡设备都有相同行为。

对 [[AxisAIManager]] 的增量设计建议：在既有 Engine/Model/Device 记录中，按播放／解码、ASR、翻译等阶段分别保存实际后端、设备身份、线程或资源限制、并发任务与回退原因。不能用一个“已选 GPU”标签概括多个子进程的全部负载。

验证分别观察单任务与并发运行的流畅性、原文识别进度、译文追赶、资源占用和退出后的释放；设备切换需确认实际生效，CPU 回退也要记录其代价。这补充已有硬件画像与测量来源，不替换当前推理主路径。

参见：[[30 Intelligence/GitHub/Daily/2026-11-20|GitHub Trending — 2026-11-20]] · [[AxisAgent]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-20-concurrent-device-allocation:end -->

<!-- trend-watch:2026-12-02-capability-maturity-compatibility:begin -->
## 2026-12-02：能力成熟度与运行环境兼容范围

[OpenVINO 2026.5.0](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0) 将新增能力按预览状态和设备范围区分，同时列出已生效的宿主支持变更及未来计划。本轮没有安装或进行性能、精度验证。

对 [[AxisAIManager]] 的增量建议：

- 在 Engine／Model／Device 之外，为具体能力记录导入或导出路径、模型架构、量化／模态、组件版本及 stable／preview 状态；文件格式名称不单独代表支持资格。
- 将“能加载”“所需模态可用”“目标设备可执行”“质量与性能已验收”分开；预览能力和 CPU／GPU 支持不自动扩展到 NPU。
- 更新前分别核对宿主版本、准备工具和推理组件依赖；应用壳可启动不代表外部引擎仍可部署。
- 兼容记录标明变更生效版本，分开处理已移除、已弃用和未来默认值计划；不提前把计划当作当前行为。

这些补充既有就绪与测量合同，不构成迁移决定，也不替换当前 llama.cpp 主路径。

参见：[[30 Intelligence/GitHub/Daily/2026-12-02|GitHub Trending — 2026-12-02]] · [[Agent Verification and Audit Plane]] · [[AxisAgent]]
<!-- trend-watch:2026-12-02-capability-maturity-compatibility:end -->

<!-- trend-watch:2026-12-05-resource-refusal-tier:begin -->
## 2026-12-05：预算拒绝来源与回收目标层级

[Magnitude CLI 0.3.17](https://github.com/magnitudedev/magnitude/releases/tag/@magnitudedev/cli@0.3.17) 收录的[资源归属修复](https://github.com/magnitudedev/magnitude/commit/3c786e4a512c873051a5d3d813bb5454e574bea2) 将独显路径的主机分配／准入拒绝归为 HostStaging，并对实际拒绝的存储层回收，而非反复释放 GPU 专家槽位。[#194](https://github.com/magnitudedev/magnitude/issues/194) 提供 Windows 用户此前能加载但不能完成请求的反馈；本轮未独立复测，也未取得该用户针对新版本的成功确认。

对 [[AxisAIManager]] 的增量设计建议：

- 资源失败记录包含资源种类、设备／存储层身份、拒绝阶段、请求量、可用预算与测量时间；主机暂存、显存、KV 和权重缓存不能混成一个总内存数。
- 回收或降级动作关联实际拒绝的资源层，并记录释放量是否进入同一准入账本；释放其他层的容量不视为本次恢复成功。
- 区分模型评估、加载、请求准入和完整生成；某个 worker 成功不自动证明另一个请求路径使用相同预算。
- 连续拒绝时保存诊断和重试关联，防止无效回收／重新增长循环；可用容量、吞吐、首 token 延迟及输出正确性仍需共同验收。

这是对既有分层驻留、并发设备分配和测量来源的补充，不构成引擎替换或性能优越性结论。

参见：[[30 Intelligence/GitHub/Daily/2026-12-05|GitHub Trending — 2026-12-05]] · [[Agent Verification and Audit Plane]] · [[Deterministic Agent Runtime]]
<!-- trend-watch:2026-12-05-resource-refusal-tier:end -->

<!-- trend-watch:2026-12-06-artifact-management-ownership:begin -->
## 2026-12-06：模型文件来源与清理管理权

[Strata v0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28) 说明用户已有模型可原地复用，删除版本只清理应用下载的文件，并将下载与 Verifying 阶段分开。本轮只核查发布记录，未运行该引擎。

对 [[AxisAIManager]] 的增量设计建议：

- 为制品记录来源、内容摘要、位置、管理归属与引用组件；发现文件、获得读取权、登记使用和拥有删除权是不同条件。
- 区分应用管理的下载、用户提供的原件与可重建派生文件；清理范围由明确记录和当前引用决定，不因文件位于可访问目录就自动删除。
- 下载完成、完整性校验、登记成功、组件激活与实际推理分别记录；中断或失败保留可恢复状态，不能把未验证文件当作就绪模型。
- 应用、控制服务、引擎和模型附件分别绑定版本；替换某个组件时重新验证对应能力，不能只看应用版本号或沿用旧调优结果。

以上是既有制品就绪和多模态组合合同的增量，不改变当前推理主路径，也不代表已核验上游清理实现。

参见：[[30 Intelligence/GitHub/Daily/2026-12-06|GitHub Trending — 2026-12-06]] · [[AxisAgent]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-12-06-artifact-management-ownership:end -->
