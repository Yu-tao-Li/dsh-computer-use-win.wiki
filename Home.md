<p align="center">
  <img src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/market/icon-180.png" alt="dsh-computer-use-win" width="96" height="96">
</p>

<p align="center"><b>让 DSH 看懂并操作你的 Windows 桌面与网页。</b><br>Let DSH see and operate your Windows desktop and web pages.</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-computer-use-win"><img alt="npm" src="https://img.shields.io/npm/v/dsh-computer-use-win?label=npm&color=blue"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Yu-tao-Li/dsh-computer-use-win/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

**简体中文** | [English](#english)

## 简体中文

这是 [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win) 的 wiki。插件让 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）看懂并操作真实的 Windows 程序与网页：网页任务优先在你已连上的 Edge / Chrome 里完成，沿用已有的登录；桌面程序默认在后台操作，必须用鼠标键盘时只借一下；随时按 Esc 或点停止按钮停下。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-dark.png">
  <img alt="使用流程：第 1 步安装插件并重开 DSH，推荐安装浏览器扩展；第 2 步在对话里布置任务，查看实时任务清单，结束后查看步骤汇总和截图；第 3 步网页优先在本地浏览器里操作，桌面程序尽量在后台操作，需要键鼠时显示提示，按 Esc 停止。" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-zh-light.png">
</picture>

### 我想……

| 我想… | 去看 |
|---|---|
| 5 分钟装好，跑通第一个任务 | [快速开始](快速开始) |
| 升级、回退到旧版或卸载 | [安装与升级](安装与升级) |
| 把任务布置得更可靠 | [使用指南](使用指南) |
| 弄清某个设置项是做什么的 | [设置详解](设置详解) |
| 边用电脑边让 DSH 干活，或者放进虚拟机里做 | [工作方式与虚拟机](工作方式与虚拟机) |
| 用我已经登录的浏览器 | [浏览器操控](浏览器操控) |
| 把常用流程存下来重复用 | [固定工作流与自我学习](固定工作流与自我学习) |
| 了解怎么停止、哪些操作要批准、数据去哪了 | [安全与隐私](安全与隐私) |
| 解决报错 | [故障排查](故障排查) · [错误码速查](错误码速查) |
| 报告问题 | [反馈问题指南](反馈问题指南) |
| 在 DSH 以外的 MCP 客户端里用 | [独立 MCP 与环境变量](独立-MCP-与环境变量) |
| 参与开发 | [架构概览](架构概览) · [开发指南](开发指南) · [参与贡献](参与贡献) |

### 全部页面

- **入门**：[快速开始](快速开始) · [安装与升级](安装与升级) · [使用指南](使用指南)
- **功能指南**：[设置详解](设置详解) · [工作方式与虚拟机](工作方式与虚拟机) · [浏览器操控](浏览器操控) · [固定工作流与自我学习](固定工作流与自我学习) · [安全与隐私](安全与隐私)
- **排错与支持**：[常见问题](常见问题) · [故障排查](故障排查) · [错误码速查](错误码速查) · [反馈问题指南](反馈问题指南)
- **参考**：[工具参考](工具参考) · [独立 MCP 与环境变量](独立-MCP-与环境变量) · [版本与兼容性](版本与兼容性) · [术语表](术语表)
- **开发与贡献**：[架构概览](架构概览) · [开发指南](开发指南) · [参与贡献](参与贡献)

### 获取帮助

- 先看[常见问题](常见问题)和[故障排查](故障排查)。
- 使用疑问发到 [Q&A 讨论区](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a)，功能建议发到 [Ideas 讨论区](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas)。
- 程序出错时，按[反馈问题指南](反馈问题指南)导出诊断文件，再[新建 Issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new)。

> **注意**：本 wiki 对应插件 **v0.6.11**（2026-12-12）。各版本的改动见 [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) 和 [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/CHANGELOG.md)。

## English

This is the wiki of [dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win). The plugin lets [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH) see and operate real Windows programs and web pages: web tasks run first in the Edge or Chrome you connected, with your existing sign-ins; desktop apps are operated in the background by default, borrowing the mouse and keyboard only when it must; and you can stop it at any time with Esc or the stop button.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-dark.png">
  <img alt="How it works: step 1, install the plugin and reopen DSH, with the browser extension recommended; step 2, give a task in the chat, follow the live task list, and check the step summary and screenshots afterwards; step 3, web pages run in your local browser first and desktop apps in the background where possible, with cues when the mouse and keyboard are needed and Esc to stop." src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/how-it-works-en-light.png">
</picture>

### I want to…

| I want to… | Read |
|---|---|
| Install it in 5 minutes and run a first task | [Quick Start](Quick-Start) |
| Update, roll back or uninstall | [Installation and Updates](Installation-and-Updates) |
| Give tasks that succeed more reliably | [Usage Guide](Usage-Guide) |
| Understand a setting | [Settings Guide](Settings-Guide) |
| Keep using my PC while DSH works, or work in a VM | [Work Modes and VMs](Work-Modes-and-VMs) |
| Use the browser I'm already signed in to | [Browser Use](Browser-Use) |
| Save procedures and reuse them | [Workflows and Learning](Workflows-and-Learning) |
| Know how to stop it, what needs approval, and where data goes | [Safety and Privacy](Safety-and-Privacy) |
| Fix an error | [Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) |
| Report a problem | [Reporting Issues](Reporting-Issues) |
| Use it in an MCP client other than DSH | [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |
| Contribute | [Architecture](Architecture) · [Development Guide](Development-Guide) · [Contributing](Contributing) |

### All pages

- **Getting started**: [Quick Start](Quick-Start) · [Installation and Updates](Installation-and-Updates) · [Usage Guide](Usage-Guide)
- **Guides**: [Settings Guide](Settings-Guide) · [Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Workflows and Learning](Workflows-and-Learning) · [Safety and Privacy](Safety-and-Privacy)
- **Help**: [FAQ](FAQ) · [Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) · [Reporting Issues](Reporting-Issues)
- **Reference**: [Tools Reference](Tools-Reference) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Releases and Compatibility](Releases-and-Compatibility) · [Glossary](Glossary)
- **Development**: [Architecture](Architecture) · [Development Guide](Development-Guide) · [Contributing](Contributing)

### Getting help

- Start with the [FAQ](FAQ) and [Troubleshooting](Troubleshooting).
- Ask questions in [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) and suggest features in [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas).
- For bugs, export the diagnostics file as described in [Reporting Issues](Reporting-Issues), then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new).

> **Note**: This wiki covers plugin **v0.6.11** (2026-12-12). What changed in each version is in [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/CHANGELOG.md).
