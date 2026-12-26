<p align="center">
  <img src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/market/icon-180.png" alt="Computer Use Win" width="96" height="96">
</p>

<p align="center"><b>让 DeepSeek Harness 与 多款 Windows AI 客户端看懂并操作你的桌面与网页。</b><br>Let DeepSeek Harness and multiple Windows AI harnesses see and operate your desktop and web pages.</p>

<p align="center">
  <a href="https://computeruse.win"><img alt="Website" src="https://img.shields.io/badge/website-computeruse.win-2563eb"></a>
  <a href="https://www.npmjs.com/package/dsh-computer-use-win"><img alt="npm" src="https://img.shields.io/npm/v/dsh-computer-use-win?label=npm&color=blue"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

**简体中文** | [English](#english)

## 简体中文

这是 **Computer Use Win**（npm 包 [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win)，官网 [computeruse.win](https://computeruse.win)）的 Wiki。它让 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）以及 Antigravity、OpenClaw、Cursor、WorkBuddy、TRAE、Qoder 等 22 款内置客户端和任意 MCP 客户端看懂并操作真实的 Windows 程序与网页：网页任务优先在你已连上的 Edge / Chrome / Firefox 142+ 里完成并沿用已有登录；桌面程序默认在后台操作，必须用鼠标键盘时只借一下；随时按 `Esc` 或点停止按钮停下。

> **v0.7.3 主要变化**：单 npm 包 `dsh-computer-use-win@0.7.3` 新增同窗口桌面批处理（1–20 步，`#238`/`#245`）与会话级 **可信构建目录**（非提权 DSH 完全权限下最多授权 8 个构建输出目录启动校验通过的无参数 EXE，`#240`/`#245`）；新增按显示器 Windows HDR 检测与 DXGI FP16 色调映射截屏（区分 Win11 ACM SDR，多屏仅替换 HDR 区域，`#235`/`#237`）；修复系统托盘冒号图标误判与完全权限无弹窗报错、补充桌面 QQ/QQNT 别名与按轮次污点隔离（`#241`–`#244`）；新增非默认盘符目录（如 `D:\Firefox`）官方 Firefox 只读注册表检测（`#246`/`#247`）；适配 **DSH `0.3.0-rc.5`** 且冷启动切换浏览器不中断在途 MCP 调用（`#239`），同步稳定对话任务卡片标签与 `health` 计划隔离。配套 **Computer Use Win 浏览器连接扩展 `0.2.1`** 不新增浏览器权限，新增布尔型跨会话标签页占用提示（`leasedElsewhere`，不泄露会话 ID 与任务内容，报错统一脱敏为 `TAB_LEASED_BY_OTHER_SESSION`，且主包双向兼容旧版 `0.2.0` 扩展）：**[Firefox 附加组件商店（Mozilla AMO）](https://addons.mozilla.org/firefox/addon/computer-use-win/) `0.2.1` 已正式上线**（同步提供 Mozilla 签名 [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) 离线持久安装），**Edge 加载项商店与 Chrome 应用商店 `0.2.1` 审核中**（线上当前为 `0.2.0` 且兼容 `v0.7.3`，过审后自动更新）。同时延续 `0.7.0`–`0.7.2` 的 22 款可搜索多客户端接入、L1–L4 服务状态诊断与数据目录权限修复、一键更新、**CUWin 插件 / DSH 官方** 二选一互斥切换与桌面 ↔ 浏览器协同能力。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-dark.png">
  <img alt="使用流程：第 1 步安装插件并重开 DSH，推荐安装浏览器扩展；第 2 步在对话里布置任务，查看实时任务清单，结束后查看步骤汇总和截图；第 3 步网页优先在本地浏览器里操作，桌面程序尽量在后台操作，需要键鼠时显示提示，按 Esc 停止。" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-light.png">
</picture>

### 我想……

| 我想… | 去看 |
|---|---|
| 5 分钟装好，跑通第一个任务 | [快速开始](快速开始) |
| 升级、回退、卸载，或在 DSH `0.3.0-rc.5` 切换引擎 | [安装与升级](安装与升级) |
| 把任务布置得更可靠、用 `/wincu` 命令与回合报告 | [使用指南](使用指南) |
| 弄清桌面模式、连接诊断和某个设置项 | [设置详解](设置详解) |
| 边用电脑边让 DSH 干活，或者放进虚拟机里做 | [工作方式与虚拟机](工作方式与虚拟机) |
| 用我已经登录的 Edge / Chrome / Firefox 浏览器 | [浏览器操控](浏览器操控) |
| 把常用流程存下来重复用、查看站点配方 | [固定工作流与操作经验](固定工作流与自我学习) |
| 了解怎么停止、哪些操作要批准、数据去哪了 | [安全与隐私](安全与隐私) |
| 解决报错、查 ACL / 扩展 / 拦截码 | [故障排查](故障排查) · [错误码速查](错误码速查) |
| 报告问题 | [反馈问题指南](反馈问题指南) |
| 在 Antigravity、OpenClaw、Cursor、WorkBuddy、TRAE、Qoder 等其他 AI 客户端里用 | [独立 MCP 与环境变量](独立-MCP-与环境变量) |
| 参与开发 | [架构概览](架构概览) · [开发指南](开发指南) · [参与贡献](参与贡献) |

### 全部页面

- **入门**：[快速开始](快速开始) · [安装与升级](安装与升级) · [使用指南](使用指南)
- **功能指南**：[设置详解](设置详解) · [工作方式与虚拟机](工作方式与虚拟机) · [浏览器操控](浏览器操控) · [固定工作流与操作经验](固定工作流与自我学习) · [安全与隐私](安全与隐私)
- **排错与支持**：[常见问题](常见问题) · [故障排查](故障排查) · [错误码速查](错误码速查) · [反馈问题指南](反馈问题指南)
- **参考**：[工具参考](工具参考) · [独立 MCP 与环境变量](独立-MCP-与环境变量) · [版本与兼容性](版本与兼容性) · [术语表](术语表)
- **开发与贡献**：[架构概览](架构概览) · [开发指南](开发指南) · [参与贡献](参与贡献)

### 获取帮助

- 官网文档与接入向导：[computeruse.win](https://computeruse.win)
- 先看[常见问题](常见问题)和[故障排查](故障排查)。
- 使用疑问发到 [Q&A 讨论区](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a)，功能建议发到 [Ideas 讨论区](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas)。
- 程序出错时，按[反馈问题指南](反馈问题指南)导出诊断文件或复制排障摘要，再[新建 Issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new)。

> **注意**：本 wiki 对应插件 **v0.7.3**（2026-12-26）。各版本的改动见 [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) 和 [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/CHANGELOG.md)。

## English

This is the wiki of **Computer Use Win** (npm package [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win), website: [computeruse.win](https://computeruse.win/)). It lets [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) and 22 preset Windows AI harnesses plus any MCP client—including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, and Qoder—see and operate real Windows programs and web pages: web tasks run first in your connected Edge, Chrome, or Firefox 142+ with existing sign-ins; desktop apps run in the background by default and borrow mouse and keyboard only when required; and you can stop at any time with `Esc` or the stop button.

> **Highlights in v0.7.3**: The single npm package (`dsh-computer-use-win@0.7.3`) adds same-window desktop batch actions (1–20 steps, `#238`/`#245`), session-scoped **Trusted build folders** (up to 8 dedicated local output folders for verified argument-free EXE launches in non-elevated Full Access runs, `#240`/`#245`), and per-monitor Windows HDR detection with DXGI FP16 tone-mapped capture (separating HDR from Win11 ACM SDR and replacing only HDR regions in multi-monitor captures, `#235`/`#237`). It fixes colon-titled Windows system tray icon false approvals and no-popup `never` policy messages, adds context-guarded desktop QQ/QQNT alias recognition with numeric per-turn taint isolation (`#241`–`#244`), detects official Firefox installed in non-default folders such as `D:\Firefox` (`#246`/`#247`), adds **DSH `0.3.0-rc.5`** support without interrupting in-flight MCP calls on cold-start browser switches (`#239`), and stabilizes chat task labels and `health` plan isolation. **Computer Use Win Browser Connector `0.2.1`** adds no browser permissions and introduces boolean cross-session tab status (`leasedElsewhere`, exposing no foreign session ID or task, with sanitized `TAB_LEASED_BY_OTHER_SESSION` errors and bidirectional `0.2.0` compatibility): **`0.2.1` is live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** (with a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for persistent offline install), while **`0.2.1` is under review on Microsoft Edge Add-ons and the Chrome Web Store** (`0.2.0` remains live and compatible with `v0.7.3`, updating automatically once approved). Core `0.7.0`–`0.7.2` capabilities remain active: searchable 22-client setup, L1–L4 Service status diagnostics and confirmed ACL repair, one-click updates, per-chat **CUWin Plugin / DSH Official** mutual exclusion, and Desktop ↔ Browser synergy.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-dark.png">
  <img alt="How it works: step 1, install the plugin and reopen DSH, with the browser extension recommended; step 2, give a task in the chat, follow the live task list, and check the step summary and screenshots afterwards; step 3, web pages run in your local browser first and desktop apps in the background where possible, with cues when the mouse and keyboard are needed and Esc to stop." src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-light.png">
</picture>

### I want to…

| I want to… | Read |
|---|---|
| Install it in 5 minutes and run a first task | [Quick Start](Quick-Start) |
| Update, roll back, uninstall, or switch engines on DSH `0.3.0-rc.5` | [Installation and Updates](Installation-and-Updates) |
| Give tasks reliably, use `/wincu` commands and replay reports | [Usage Guide](Usage-Guide) |
| Understand desktop modes, Connection diagnostics, or a setting | [Settings Guide](Settings-Guide) |
| Keep using my PC while DSH works, or work in a VM | [Work Modes and VMs](Work-Modes-and-VMs) |
| Use the Edge, Chrome, or Firefox browser I am already signed in to | [Browser Use](Browser-Use) |
| Save procedures, reuse workflows, and inspect site recipes | [Workflows and Task Notes](Workflows-and-Learning) |
| Know how to stop it, what needs approval, and where data goes | [Safety and Privacy](Safety-and-Privacy) |
| Fix an error, ACL warning, or block code | [Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) |
| Report a problem | [Reporting Issues](Reporting-Issues) |
| Use it in Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, or another MCP client | [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |
| Contribute | [Architecture](Architecture) · [Development Guide](Development-Guide) · [Contributing](Contributing) |

### All pages

- **Getting started**: [Quick Start](Quick-Start) · [Installation and Updates](Installation-and-Updates) · [Usage Guide](Usage-Guide)
- **Guides**: [Settings Guide](Settings-Guide) · [Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Workflows and Task Notes](Workflows-and-Learning) · [Safety and Privacy](Safety-and-Privacy)
- **Help**: [FAQ](FAQ) · [Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) · [Reporting Issues](Reporting-Issues)
- **Reference**: [Tools Reference](Tools-Reference) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Releases and Compatibility](Releases-and-Compatibility) · [Glossary](Glossary)
- **Development**: [Architecture](Architecture) · [Development Guide](Development-Guide) · [Contributing](Contributing)

### Getting help

- Website & multi-harness setup guide: [computeruse.win](https://computeruse.win/)
- Start with the [FAQ](FAQ) and [Troubleshooting](Troubleshooting).
- Ask questions in [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) and suggest features in [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas).
- For bugs, export diagnostics or copy a troubleshooting summary as described in [Reporting Issues](Reporting-Issues), then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new).

> **Note**: This wiki covers plugin **v0.7.3** (2026-12-26). What changed in each version is in [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/CHANGELOG.md).
