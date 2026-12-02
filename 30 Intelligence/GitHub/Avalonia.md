---
type: intelligence-index
topic: avalonia
status: active
tags:
  - github
  - avalonia
  - desktop
  - cross-platform
---

# Avalonia 趋势索引

## 关注方向

- Avalonia 12+
- XAML / AXAML tooling
- Desktop / Mobile / Browser
- NativeAOT
- Skia / Composition
- 高性能数据展示
- Agent Desktop 跨平台实现

## 评估重点

- Windows 下与 WPF/WinUI 的性能差异
- Designer / Preview / Hot Reload 工具链
- NativeAOT 与发布体积
- 高 DPI、多窗口、复杂 XAML、虚拟化
- 与 MCP、Local AI、系统级工具集成的成本

关联：[[DotNet]] · [[Agent]] · [[WinUI]]


## 2026-09-29 变化

`wieslawsoltes/CDP` 值得作为 Avalonia 新的工程化观察点：它为 Avalonia 应用提供 CDP 风格 inspection/automation surface，并结合 Playwright、MCP、截图、输入和 headless E2E。

这带来一个新的 UI Framework Qualification 维度：**Agent 可操作性 / 可验证性**。

除了启动速度、RAM、GPU、Streaming、视觉还原和开发效率，未来还应比较：

- Visual Tree 是否可以结构化读取；
- UI Automation / Accessibility 暴露是否稳定；
- 是否支持 headless / automated E2E；
- Agent 能否可靠定位控件而非依赖坐标；
- 修改后是否可以通过结构化状态和视觉证据双重验证。

这不构成继续或放弃 Avalonia 的单独理由，但它直接关系到 Agent 辅助 UI 开发、自动验收和 Computer Use 的可靠性。

参见：[[GitHub Trending — 2026-09-29]] · [[Agent]] · [[DotNet]]

<!-- trend-watch:2026-11-10-event-state-consistency:begin -->
## 2026-11-10：事件时序、自动化名称与异常清理

[Avalonia 12.1.6](https://github.com/AvaloniaUI/Avalonia/releases/tag/12.1.6) 的 11 月 9 日发行记录补充了可验证性样本：激活事件前设置窗口活动状态、用可见单元格内容生成 TableView 行自动化名称，以及绘制开始失败时释放 Vulkan 设备锁。

对 Axis 桌面应用的设计推论：

- 事件处理程序读取到的状态应与刚触发的事件一致，不能只检查事件是否触发。
- 自动化名称用于可读识别，仍需独立对象身份和定位范围；文本相同不证明目标相同。
- 图形初始化和绘制异常后检查资源释放与恢复路径，不以正常关闭的结果替代失败路径验证。

本轮未构建或实测 Avalonia 应用，不改变既有 UI 技术路线；这些是后续按目标版本验证的回归场景。

参见：[[30 Intelligence/GitHub/Daily/2026-11-10|GitHub Trending — 2026-11-10]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-10-event-state-consistency:end -->

<!-- trend-watch:2026-11-24-binding-feedback-automation:begin -->
## 2026-11-24：12.2.0 的绑定反馈与自动化关系

[Avalonia 12.2.0](https://github.com/AvaloniaUI/Avalonia/releases/tag/12.2.0) 于 11 月 23 日发布。除 Fluent 2、FlexPanel 和视觉几何命中测试外，发行记录包含避免双向绑定把源刚发布的值写回、Windows UIA `LabeledBy`、自动化 peer 移到新父节点后的关系保留，以及剪贴板争用时的读取重试。

对 Axis 桌面应用的增量研究建议：

- 分别核对源通知与用户编辑引起的回写，避免重复领域动作；绑定能显示值不等于反馈路径正确。
- 主题和布局改变后同时验证实际命中区域与自动化关系；可见标签、UIA 关联和稳定对象身份分别记录。
- 控件移动、重新挂接及外部剪贴板占用属于独立场景；重试成功与最终内容验证分别取证，失败时保留原因。

本轮仅核对官方发布记录，未升级、构建或运行 .NET 项目。这些是后续资格验证范围，不是性能比较结果或当前技术路线变更。

参见：[[30 Intelligence/GitHub/Daily/2026-11-24|GitHub Trending — 2026-11-24]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-11-24-binding-feedback-automation:end -->

<!-- trend-watch:2026-12-02-completion-focus-reentrancy:begin -->
## 2026-12-02：任务完成重入与焦点输入连续性

[Avalonia 12.2.1](https://github.com/AvaloniaUI/Avalonia/releases/tag/12.2.1) 收录 [#23002](https://github.com/AvaloniaUI/Avalonia/pull/23002) 的 dispatcher 锁外任务完成，以及 [#23014](https://github.com/AvaloniaUI/Avalonia/pull/23014) 的嵌套焦点／IME 修复。本轮仅核查官方说明，未运行或修改 .NET 项目。

对 [[AxisAgent]] 桌面端的增量验收建议：

- 将内部状态提交与可能触发外部续体、回调的完成通知分开考虑；成功和异常完成都覆盖同步重绘或重新派发带来的重入。
- 焦点处理程序引起新的焦点变化后，旧转换不能再以过期目标覆盖当前输入法连接或发出不符合当前状态的通知。
- 自动补全选择后实际继续输入，分别观察焦点属性、IME 客户端、软件键盘和最终文本；仅看光标或画面不足以证明输入连续。
- 桌面原生与浏览器 DOM 的焦点后端分别验证，不把一端成功自动推导为另一端通过。

上述场景扩展既有事件时序与自动化资格范围，不代表框架性能比较结果，也不改变当前 UI 技术路线。

参见：[[30 Intelligence/GitHub/Daily/2026-12-02|GitHub Trending — 2026-12-02]] · [[DotNet]] · [[Agent Verification and Audit Plane]]
<!-- trend-watch:2026-12-02-completion-focus-reentrancy:end -->
