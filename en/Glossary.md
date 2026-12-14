[简体中文](术语表) | **English**

Common terms in this wiki and on the settings page, grouped by topic.

## Basics

| Term | Chinese | Meaning |
|---|---|---|
| DSH | DeepSeek Harness | The host program this plugin runs in: the DSH Desktop app, or `dsh web` started from a command line |
| Computer use | 电脑操控 | Letting AI operate programs and web pages on the computer; also the name of this plugin's page in DSH settings |
| MCP | Model Context Protocol | The standard protocol AI uses to call external tools. This plugin is an MCP server |
| MCP bridge | MCP 桥 | DSH's official `@deepseek-ai/dsh-mcp-client`, which connects the plugin's tools to DSH |
| wincu | — | The plugin's short name in DSH: tool prefix `mcp__wincu__`, chat command `/wincu` |
| Profile | profile | A DSH configuration set: `desktop` for the desktop app, `web` for the web version. The plugin works in the profile it is installed in |
| Plugin data folder | 插件数据目录 | `%USERPROFILE%\.dsh\dsh-computer-use-win` by default; holds browser profiles, workflows, notes and more |

## Observing and acting

| Term | Chinese | Meaning |
|---|---|---|
| UI Automation (UIA) | UI 自动化 | The Windows accessibility interface the plugin uses to read controls and operate buttons and input boxes |
| Control tree | 控件树 | The hierarchy of all controls in a window |
| OCR | 文字识别 | Optical character recognition. The plugin uses the OCR built into Windows |
| Local icon detection | 本机识别图标 | An optional feature that recognizes toolbar icons with a local OmniParser model |
| Element action | 控件操作 | Acting on a control by its ID rather than screen coordinates; most can run in the background |
| Sent / observed | 已发送 / 已确认 | How much a result proves. "Sent" only means the input went out; "observed" means the expected change was seen |
| Observation budget | 观察预算 | A limit on the size of a single read; 64 KiB by default in the Lazy preset |

## Work modes

| Term | Chinese | Meaning |
|---|---|---|
| Low disruption | 少打扰 | The default work mode. Works in the background and only briefly borrows the mouse and keyboard when it must |
| Hidden desktop | 后台桌面 | In Low disruption, the invisible desktop where apps DSH opens run |
| Foreground | 前台操作 | DSH has the mouse and keyboard to itself; the fastest and steadiest mode |
| Virtual machine | 虚拟机 | Working inside Hyper-V, Windows Sandbox, VirtualBox or a remote Windows |
| Windows Sandbox (WSB) | Windows 沙盒 | The disposable virtual desktop built into Windows, cleared when it closes |
| WinRM | Windows Remote Management | Windows' remote management protocol, used to connect to a remote Windows (experimental) |

## Cues and stopping

| Term | Chinese | Meaning |
|---|---|---|
| Takeover cues | 接管提示 | While DSH uses your mouse and keyboard: a glow on the screen edges, a banner and the DSH pointer |
| Progress overlay | 思考与操作浮窗 | A semi-transparent window in a screen corner showing what DSH is doing |
| Task list | 任务清单 | This turn's task progress shown in the chat, in **Plan** or **Auto** mode |
| Corner failsafe | 角落急停 | Resting the mouse in the top-left corner of the screen for 500 ms refuses further foreground input |

## Browser

| Term | Chinese | Meaning |
|---|---|---|
| Browser lane | 浏览器通道 | The plugin's path for reading and writing web pages directly, without screenshots and coordinates |
| Your browser | 本地浏览器 | Your own Chrome or Edge |
| Browser Connector | 浏览器连接扩展 | The extension that connects DSH to your browser; works in Chrome and Edge |
| DSH browser | DSH 专用浏览器 | A browser the plugin starts separately, with a DSH-blue window frame |
| Headless | 无头模式 | The browser runs in the background without a window |
| Keep sign-ins | 保留网站登录 | Lets the DSH browser remember sign-ins |
| Remote debugging | 远程调试连接 | A fallback for connecting your browser when the extension can't be installed |
| Native Messaging | Native Messaging | The mechanism browser extensions use to talk to local programs; the extension connects to the plugin through it |
| CDP | Chrome DevTools Protocol | The debugging protocol of Chrome and Edge |
| WebDriver BiDi | WebDriver BiDi | A standard browser automation protocol; the plugin uses it for Firefox |

## Tools and settings

| Term | Chinese | Meaning |
|---|---|---|
| Tool loading preset | 工具加载方案 | All, Lite, Lazy or Custom: which tools load at start |
| Lazy | 懒启动 | Loads only the management tool at start and the rest on demand |
| Chat switch | 对话开关 | Turns computer use on or off in a single chat |
| Approval | 批准 | A confirmation DSH shows before a sensitive action, valid for that one call only |
| Full access | 完全权限 | A DSH permission preset that lets the agent run commands without asking |
| Diagnostics TXT | 诊断 TXT | The diagnostics file exported by **Report a problem** on the settings page |

## Workflows and learning

| Term | Chinese | Meaning |
|---|---|---|
| Saved workflow | 固定工作流 | A saved procedure you can replay with one sentence |
| Draft | 草稿 | A recorded or imported workflow not yet confirmed and saved |
| Needs recheck | 待复验 | A workflow that met a changed page during a replay and waits for your confirmation |
| Learning | 自我学习 | Writing down what worked so DSH uses it next time |
| Learning note | 经验 | A short note kept per app or site |

## Related pages

[Quick Start](Quick-Start) · [FAQ](FAQ)
