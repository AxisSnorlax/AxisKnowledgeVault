---
type: intelligence-index
topic: winui
status: active
tags:
  - github
  - winui
  - windows-app-sdk
  - desktop
---

# WinUI 3 趋势索引

## 关注方向

- Windows App SDK
- WinUI 3 框架与控件
- XAML tooling / designer / preview
- Fluent / Mica / Acrylic / Composition
- Windowing / App Lifecycle / Notifications
- .NET 10 Desktop
- WinUI + Agent Desktop

## 对 AxisAgent 的关注点

- 高性能 Streaming UI
- ItemsRepeater / 虚拟化
- Markdown / CodeBlock / ToolCall 组件化
- 多 Pane 与 NavigationView
- Composition 动画
- Window / AppWindow 管理
- 与 Windows 原生能力集成

## 2026-09-10 变化

`microsoft/win-dev-skills` 值得提升为 WinUI Agent 开发的一线参考源。它由 Microsoft 官方维护，以 Agent Plugins 1.0 形式面向 GitHub Copilot、Claude Code 与 OpenAI Codex 提供 WinUI 3 / Windows App SDK 专用能力，覆盖：

- WinUI 开发工作流
- Fluent / Mica 设计
- Code Review
- UI 自动化测试
- Packaging
- WPF → WinUI Migration
- Session Report
- 开发环境 Setup

同时配套 WinApp CLI、Roslyn Analyzer 与 WinRT/.NET Metadata 工具。其价值不在“替代 Visual Studio”，而在于让 Agent 能获得更可靠、可版本化的 WinUI 专用规则和工具链，而不是从通用 WPF/UWP/XAML 知识中猜实现。

对 [[AxisAgent]]：若未来桌面端采用 WinUI 3，应把 `microsoft/win-dev-skills + WinApp CLI + 自有项目规则/Analyzer` 作为 Agent 编程基线候选，并继续保留真实 Build/Test/UIA/Packaging 门禁。

参见：[[GitHub Trending — 2026-09-10]]

## 2026-09-11 变化

今天没有新的 WinUI 框架级突破，但出现两个值得加入 **UI Framework Qualification** 的真实应用样本：

### files-community/Files

- C# Daily Trending 约 **+208 stars/day**。
- 仓库标签包含 `.NET / Fluent / WinAppSDK / WinUI / XAML`。
- 适合作为现代 Windows 原生桌面 UI 的参考：Navigation、文件列表、窗口行为、上下文菜单、主题和 Shell 集成。

### luolangaga/tubatools

- C# Weekly Trending 约 **+686 stars/week**。
- README 明确为 **WinUI 3 + .NET 10** 社区重构版。
- 功能密度较高，包含大量工具卡片、硬件监控、AI 助手、亮暗主题和“快速模式”（可关闭界面动画）。
- 对 [[AxisAgent]] 的价值在于：它比 Gallery/Sample 更接近复杂 Windows 工具工作台，可用于评估实际布局、样式组织、动画成本和高密度页面表现。

这两者只能作为工程/视觉参考，不能凭 Star 或截图推导 WinUI 性能优于 Avalonia/WPF；框架迁移仍应通过同一页面、同一数据量、同一机器的真实 Benchmark 决定。

另外，本轮发现 `asklar/lvt` 这一低星但高相关工具：它可统一读取 WinUI 3、WPF、WinForms、Avalonia、Chromium 等 UI Tree，并通过 MCP/UIA 驱动 Windows 应用。虽然当前仅约 24 stars，不属于趋势爆点，但其“framework-native visual tree + UIA + MCP”思路值得 [[AxisAgent]] 的 Computer Use / UI Verification 原型验证。

参见：[[GitHub Trending — 2026-09-11]]

关联：[[Agent]] · [[DotNet]] · [[AxisAgent]]

<!-- trend-watch:2026-10-24-recovery-snapshots:begin -->
## 2026-10-24：恢复决策期间保护已有快照

[DeskBox v1.5.9](https://github.com/Tianyu199509/DeskBox/releases/tag/v1.5.9)（10 月 23 日）记录了配置缺失时的恢复选择，并在决定前暂停定时快照；更新器另有失败退避与计费网络处理。这为 WinUI 桌面应用的数据生命周期提供了具体样本。

对 [[AxisAgent]] 的设计推论：启动检测、快照资格校验、用户恢复选择及后台保存需要共享明确状态；不能在恢复决定前让默认状态覆盖仅存证据。可把“配置缺失但备份存在”列为恢复验收场景，分别核对恢复和重新开始后的数据归属。

这是发布说明支持的研究候选。本轮未安装或独立复验项目的测试、签名与 Native AOT 发布结果，不能据此宣称 WinUI 性能或部署资格通过。

参见：[[30 Intelligence/GitHub/Daily/2026-10-24|GitHub Trending — 2026-10-24]]
<!-- trend-watch:2026-10-24-recovery-snapshots:end -->

<!-- trend-watch:2026-11-11-reactor-maturity:begin -->
## 2026-11-11：Reactor 的编写层与工具成熟度

[Microsoft.UI.Reactor README](https://github.com/microsoft/microsoft-ui-reactor) 描述真实 WinUI 控件之上的声明式 C# 编写方式，并给核心、DevTools、数据及异步能力分别标记成熟度。[0.1.0-preview.17](https://github.com/microsoft/microsoft-ui-reactor/releases/tag/v0.1.0-preview.17) 仍为预发布，框架、可选扩展、诊断包、Skill Kit 与 Visual Studio 内嵌预览分开交付。

对 [[AxisAgent]] 的研究建议：

- 将编写方式与底层 WinUI 平台分开，保留现有 XAML／MVVM 互操作及技术选择。
- 按所需功能核对成熟度、实际包版本和工具依赖；核心可用不证明预览工具、可访问性或 AOT 路径全部通过。
- 评价增量协调与控件复用时同时核对状态、焦点、DPI 和诊断输出；调试工具可用不等于可默认随正式产品开放。

本轮未安装框架、CLI 或 VSIX，也未开展代码迁移；此项为候选观察，不构成项目切换依据。

参见：[[30 Intelligence/GitHub/Daily/2026-11-11|GitHub Trending — 2026-11-11]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-11-reactor-maturity:end -->

<!-- trend-watch:2026-11-13-release-mode-qualification:begin -->
## 2026-11-13：发布通道、合成模式与动态数据验证

[WinUI / WinAppSDK 2.6.5](https://github.com/microsoft/microsoft-ui-xaml/releases/tag/winui3%2Frelease%2F2.6.5) 修复多显卡／显示器渲染及合成接口缺失问题，并明确 System Composition Engine 模式下 content islands 与 XAML windows 的系统背景限制。[2.6.6-experimental 发布记录](https://github.com/microsoft/microsoft-ui-xaml/releases) 则新增 TableView 层级／实时整形、Chart UIA 与可选的滚动视口外绘制；两者页面均显示 11 月 11 日，但发布通道不同。

对 [[AxisAgent]] 的设计推论：

- UI 资格记录绑定包版本、稳定／实验通道、系统版本和实际合成模式；不从更高版本号推导全部能力可用。
- 多显卡、多显示器与背景材质分别验证，保留回退模式及不支持原因。
- 动态排序、分组和层级变动后重新核对对象身份、可见内容与自动化树；增加 UIA 接口不自动证明定位始终稳定。
- 视口外绘制是独立选项；启用后另验视觉、命中测试和裁剪行为，不凭可见结果猜测输入区域。

这是待验证的研究候选，本轮未升级框架或修改 XAML，不改变现有 UI 技术路线。

参见：[[30 Intelligence/GitHub/Daily/2026-11-13|GitHub Trending — 2026-11-13]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-13-release-mode-qualification:end -->

<!-- trend-watch:2026-11-19-native-release-qualification:begin -->
## 2026-11-19：NativeAOT 制品与输入／关闭过程验证

[FluentCleaner 26.11.99](https://github.com/builtbybel/FluentCleaner/releases/tag/26.11.99) 提供 WinUI 3 NativeAOT 预览样本：设置和应用清单读取使用生成代码，并移除该应用未使用的 AI 依赖。作者报告的启动收益是其单机数据，本轮未独立复测；Modern 与 Classic 是独立构建，不能混合比较。

本轮同时首次核对到 [WinUI / WinAppSDK 2.7.0](https://github.com/microsoft/microsoft-ui-xaml/releases/tag/winui3%2Frelease%2F2.7.0)，官方日期为 11 月 17 日。它修复 System 合成模式下的 DPI 输入偏移，以及 XAML 线程退出后后台读取 `Window.DispatcherQueue` 的崩溃；这与应用是否使用 NativeAOT 是不同层面的证据。

对 [[AxisAgent]] 的增量研究建议：

- 按具体制品记录框架版本、架构、编译／部署方式及裁剪依赖；配置兼容与应用清单读取独立验证，不能仅凭体积减小判断兼容性通过。
- 性能比较保持工作负载、机器、输入与测量边界一致，区分首帧、可交互和实际任务完成；同时保留冷／热启动条件，避免把依赖删减的收益全部归因于编译方式。
- 验证 DPI 变换后的输入命中，并覆盖窗口关闭后迟到的后台访问；视觉正常和某次启动成功不足以覆盖这些生命周期路径。

这是候选资格范围的补充，未构建、测试或迁移现有 .NET 项目，不改变当前 UI 技术路线。

参见：[[30 Intelligence/GitHub/Daily/2026-11-19|GitHub Trending — 2026-11-19]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-19-native-release-qualification:end -->

<!-- trend-watch:2026-11-23-native-release-followup:begin -->
## 2026-11-23：NativeAOT 发布状态跟进

[FluentCleaner 26.11.108](https://github.com/builtbybel/FluentCleaner/releases/tag/26.11.108)（页面显示 11 月 19 日）宣布 NativeAOT 构建结束预览，并说明设置中的语言列表曾因残余反射依赖路径为空，已在重传制品及本版修复。这更新了 11 月 19 日对 26.11.99 预览的观察，旧日期记录继续保留。

对 [[AxisAgent]] 的增量研究建议：制品身份记录版本之外还应保留文件摘要，验收覆盖语言选择等低频设置路径；启动和首帧数据不能独自证明所有动态访问路径可用。作者结束预览的声明与本机资格验证分别记录，本轮未下载制品、复测性能或迁移 .NET 项目。

参见：[[30 Intelligence/GitHub/Daily/2026-11-23|GitHub Trending — 2026-11-23]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-23-native-release-followup:end -->

<!-- trend-watch:2026-12-01-deployment-elevation-observation:begin -->
## 2026-12-01：部署形态、提升权限与观测状态

[FluentCleaner 26.12.02](https://github.com/builtbybel/FluentCleaner/releases/tag/26.12.02) 区分 Store 与 ZIP 的状态路径和启动方式，并修复提升权限时的文件选择。[Microsoft Pickers 文档](https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.windows.storage.pickers?view=windows-app-sdk-2.0) 确认新旧 API 的提升权限支持不同。本轮未运行该应用。

对 [[AxisAgent]] 的增量资格建议：

- 安装目录、可写数据目录和启动身份分别建模；更新后路径改变不应令重启或计划任务继续依赖失效的安装路径。
- 按部署方式、普通／提升权限和实际 picker API 验证导入导出、配置持久化与重启；同一界面正常显示不证明这些路径都可用。
- 数值与调用状态分开。[GetSpaceUsed 合同](https://learn.microsoft.com/en-us/windows/win32/api/emptyvc/nf-emptyvc-iemptyvolumecache-getspaceused) 区分未知大小、计算失败和取消；应保存权限条件、状态码与覆盖范围，不能将零、未知、失败或未探测统一解释为没有内容。
- 原生后端提供能力不代表应用已获操作授权，也不证明实际效果已验证；扫描、选择、执行和结果读回继续分开。

这些是研究验收条件，不是已完成的 Windows 兼容性测试。项目所述 Store 提交审核状态也不等于已上架。

参见：[[30 Intelligence/GitHub/Daily/2026-12-01|GitHub Trending — 2026-12-01]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-12-01-deployment-elevation-observation:end -->

<!-- trend-watch:2026-12-04-package-write-view:begin -->
## 2026-12-04：包内写入视图与外部效果验证

[FluentCleaner 26.12.04](https://github.com/builtbybel/FluentCleaner/releases/tag/26.12.04) 报告 Store 版曾因私有注册表视图导致设置写入未产生预期系统效果；新版包修复仍在审核。[Microsoft flexible virtualization 文档](https://learn.microsoft.com/en-us/windows/msix/desktop/flexible-virtualization) 说明相关 HKCU／AppData 写入的可见性及卸载保留行为受虚拟化声明和系统版本影响。本轮未安装或复现该应用。

对 [[AxisAgent]] 的增量资格建议：

- 写入与读回同时关联包身份、部署方式、目标位置和实际观察视图；同一应用看到自己的写入，不自动证明包外消费者能看到。
- 将实际目标系统或消费进程的观测纳入验收；配置保存成功、进程内读回成功和系统行为改变分别表示。
- 清单能力、提升权限与资源可见性分别核对；不能仅为让结果可见就默认关闭全部虚拟化或扩大权限。
- 保留已发布包版本、待审包版本与 ZIP 版本各自状态。今天作者报告旧 Store 包已上架，更新 12 月 1 日的观察，但不倒改当时记录，也不声称待审修复已经交付。

这是对部署／提升权限合同的补充，不把该应用的个别故障推广为所有 MSIX 包的通用行为。

参见：[[30 Intelligence/GitHub/Daily/2026-12-04|GitHub Trending — 2026-12-04]] · [[Agent Verification and Audit Plane]] · [[Professional Software Agent Surface]]
<!-- trend-watch:2026-12-04-package-write-view:end -->
