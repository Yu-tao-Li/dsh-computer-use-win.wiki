<p align="center">
  <img src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/market/icon-180.png" alt="Computer Use Win" width="96" height="96">
</p>

<p align="center"><b>让 DeepSeek Harness 与 22+ 款 Windows AI 客户端看懂并操作你的桌面与网页。</b><br>Let DeepSeek Harness and 22+ Windows AI harnesses see and operate your desktop and web pages.</p>

<p align="center">
  <a href="https://computeruse.win"><img alt="Website" src="https://img.shields.io/badge/website-computeruse.win-2563eb"></a>
  <a href="https://www.npmjs.com/package/dsh-computer-use-win"><img alt="npm" src="https://img.shields.io/npm/v/dsh-computer-use-win?label=npm&color=blue"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

**简体中文** | [English](#english)

## 简体中文

这是 **Computer Use Win**（npm 包 [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win)，官网 [computeruse.win](https://computeruse.win)）的 Wiki。它让 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）以及 Antigravity、OpenClaw、Cursor、WorkBuddy、TRAE、Qoder 等 22 款内置客户端和任意 MCP 客户端看懂并操作真实的 Windows 程序与网页：网页任务优先在你已连上的 Edge / Chrome / Firefox 142+ 里完成并沿用已有登录；桌面程序默认在后台操作，必须用鼠标键盘时只借一下；随时按 `Esc` 或点停止按钮停下。

> **v0.7.2 主要变化**：单 npm 包 `dsh-computer-use-win@0.7.2` 适配 **DSH `0.3.0-rc.4`**，设置页改用 DSH 原生控件与分段式 **默认操控引擎** 切换（`#205`、`#229`、`#233`），**新对话默认** 可选 **记住上次** 或 **始终关闭**；标题栏 **更新** 改为真正的一键更新（自动更新入口移至更新进度与完成提示，`#199`）；底部 **配置其他 AI 客户端**（`内置 22 款 · MCP 通用`，默认完全不运行）新增支持 A–Z 检索的客户端选择器（`#230`）；顶部常驻 **服务状态** 栏与 L1–L4 **连接诊断** 新增确定性上游排查指引、只读白名单 **复制给 DSH 排查** 按钮（`#224`）以及数据目录 NTFS 权限诊断与经确认后仅限 CUWin 目录的 **重设数据目录权限**（`#208`、`#219`、`#222`、`#225`）；修复 Brave 原生宿主注册与 Chrome++ `version-<arch>.dll` 识别问题（`#195`、`#197`）；独立 `wcu-settings web` 设置页加入损坏配置安全备份与恢复（`#228`）；新增可选 **忽略模拟 Esc** 开关（`#201`）。配套 **Computer Use Win 浏览器连接扩展 `0.2.0`** 已在 **Edge 加载项商店、Chrome 应用商店与 Firefox 附加组件商店（Mozilla AMO）三大商店全面上线**（Firefox 亦提供 Mozilla 签名 [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) 离线持久安装；随主包 `browser-extension\` 目录供开发者模式使用并附带操作记录视图 `#189`）。同时延续 `0.7.0`–`0.7.1` 的 **CUWin 插件 / DSH 官方** 二选一互斥切换、提权管道最小 ACE 连接修复、人工交接、工作流录制回放、离线 HTML 回合报告及桌面 ↔ 浏览器文件/数据交接能力。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-dark.png">
  <img alt="使用流程：第 1 步安装插件并重开 DSH，推荐安装浏览器扩展；第 2 步在对话里布置任务，查看实时任务清单，结束后查看步骤汇总和截图；第 3 步网页优先在本地浏览器里操作，桌面程序尽量在后台操作，需要键鼠时显示提示，按 Esc 停止。" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-light.png">
</picture>

### 我想……

| 我想… | 去看 |
|---|---|
| 5 分钟装好，跑通第一个任务 | [快速开始](快速开始) |
| 升级、回退、卸载，或在 DSH `0.3.0-rc.4` 切换引擎 | [安装与升级](安装与升级) |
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

> **注意**：本 wiki 对应插件 **v0.7.2**（2026-12-22）。各版本的改动见 [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) 和 [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.2/CHANGELOG.md)。

## English

This is the wiki of **Computer Use Win** (npm package [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win), website: [computeruse.win](https://computeruse.win/)). It lets [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) and 22 preset Windows AI harnesses plus any MCP client—including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, and Qoder—see and operate real Windows programs and web pages: web tasks run first in your connected Edge, Chrome, or Firefox 142+ with existing sign-ins; desktop apps run in the background by default and borrow mouse and keyboard only when required; and you can stop at any time with `Esc` or the stop button.

> **Highlights in v0.7.2**: The single npm package (`dsh-computer-use-win@0.7.2`) adds **DSH `0.3.0-rc.4`** support with native DSH settings controls and a segmented **Default control engine** switcher (`#205`, `#229`, `#233`), one-click title-bar **Update** (moving the **Auto-update** prompt to the progress card and completion dialog, `#199`), and a searchable A–Z picker for all **22 AI client presets** under **Configure other AI clients** (`22 presets · Any MCP`, strictly dormant by default, `#230`). The persistent top **Service status** bar and L1–L4 **Connection diagnostics** add deterministic upstream guidance with static allowlisted **Copy prompt for DSH** buttons (`#224`) plus NTFS data-folder ACL diagnostics and a confirmed CUWin-only **Reset folder permissions** action (`#208`, `#219`, `#222`, `#225`). Also adds Brave native-host registration and Chrome++ `version-<arch>.dll` detection fixes (`#195`, `#197`), safe corrupt-config backup and recovery in standalone `wcu-settings web` (`#228`), and an optional **Ignore injected Esc** switch (`#201`). **Computer Use Win Browser Connector `0.2.0`** is **live across all three stores**—Microsoft Edge Add-ons, Chrome Web Store, and [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (with a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) for persistent offline install; the bundled developer-mode `browser-extension\` folder also includes the Activity history view `#189`). Core `0.7.0`–`0.7.1` capabilities remain active: per-chat **CUWin Plugin / DSH Official** mutual exclusion, elevated named-pipe minimal ACE connectivity, human handoffs, v2 workflow recording and replay, offline HTML replay reports, and Desktop ↔ Browser file and data handoff.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-dark.png">
  <img alt="How it works: step 1, install the plugin and reopen DSH, with the browser extension recommended; step 2, give a task in the chat, follow the live task list, and check the step summary and screenshots afterwards; step 3, web pages run in your local browser first and desktop apps in the background where possible, with cues when the mouse and keyboard are needed and Esc to stop." src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-light.png">
</picture>

### I want to…

| I want to… | Read |
|---|---|
| Install it in 5 minutes and run a first task | [Quick Start](Quick-Start) |
| Update, roll back, uninstall, or switch engines on DSH `0.3.0-rc.4` | [Installation and Updates](Installation-and-Updates) |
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

> **Note**: This wiki covers plugin **v0.7.2** (2026-12-22). What changed in each version is in [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.2/CHANGELOG.md).
