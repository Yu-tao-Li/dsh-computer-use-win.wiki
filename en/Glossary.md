[简体中文](术语表) | **English**

Common terms in this wiki and on the settings page, grouped by topic.

## Basics

| Term | Chinese | Meaning |
|---|---|---|
| Computer Use Win | Computer Use Win | Product brand name, official site [computeruse.win](https://computeruse.win/), published on npm as `dsh-computer-use-win` |
| DSH | DeepSeek Harness | The host program this plugin runs in: the DSH Desktop app, or `dsh web` started from a command line |
| Computer use | 电脑操控 | Letting AI operate programs and web pages on the computer; also the name of this plugin's page in DSH settings |
| CUWin Plugin / DSH Official mutual exclusion | CUWin 插件 / DSH 官方二选一 | Starting with DSH `0.3.0-rc.3`, each chat activates **either** **CUWin Plugin** **or** **DSH Official**—never both simultaneously. Switching hides the other engine's tools and prompt without altering official settings |
| Harness (AI client) | Harness（AI 客户端） | Any Windows AI client connecting to **Computer Use Win** over local `stdio` MCP alongside **DeepSeek Harness** (22 built-in presets including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, and Qoder, plus any MCP client), configured via **Configure other AI clients** (`22 presets · Any MCP`) or on demand with bundled `wcu-install` (dormant by default) |
| Local Web Settings UI (`wcu-settings web`) | 本机 Web 设置页 | On-demand `127.0.0.1` web UI started via `wcu-settings web --harness <id>` for standalone harnesses; provides presets, Connection Doctor, shortcut recording, and per-harness settings, then exits automatically when idle |
| MCP | Model Context Protocol | The standard protocol AI uses to call external tools. This plugin is an MCP server |
| MCP bridge | MCP 桥 | DSH's official `@deepseek-ai/dsh-mcp-client`, which connects the plugin's tools to DSH |
| `wincu` | — | The plugin's internal protocol and config identifier: tool prefix `mcp__wincu__`, chat command `/wincu`, engine key `desktopEngine: "wincu"`; product brand is **Computer Use Win**, while **CUWin Plugin** is the literal label in the DSH Desktop composer toggle |
| Profile | profile | A DSH configuration set: `desktop` for the desktop app, `web` for the web version. The plugin works in the profile it is installed in |
| Plugin data folder | 插件数据目录 | `%USERPROFILE%\.dsh\dsh-computer-use-win` by default; holds browser profiles, workflows, and notes. Standalone harnesses isolate data under `harnesses\<id>` via `WCU_HARNESS_ID` |

## Observing and acting

| Term | Chinese | Meaning |
|---|---|---|
| UI Automation (UIA) | UI 自动化 | The Windows accessibility interface the plugin uses to read controls and operate buttons and input boxes |
| Control tree | 控件树 | The hierarchy of all controls in a window |
| OCR | 文字识别 | Optical character recognition. The plugin uses built-in Windows WinRT OCR (reading Raw BGRA buffers directly from v0.7.0) |
| Local icon detection | 本机识别图标 | An optional feature that recognizes toolbar icons with a local OmniParser model |
| Pixel coordinate grid (`grid: "coords"`) | 像素坐标标尺网格 | Opt-in translucent pixel-coordinate ruler overlay for pure-bitmap windows (VMware, Hyper-V, VirtualBox, RDP, VNC) and browser screenshots (`#165`), supporting multi-monitor negative coordinates and zoomed crops while skipping password fields and staying out of OCR |
| Element action | 控件操作 | Acting on a control by its ID rather than screen coordinates; most can run in the background |
| Sent / observed (`v7` outcomes) | 已发送 / 已确认（四态回执） | How much a result proves. From v0.7.0, actions return unified four-state outcomes (`confirmed`, `unconfirmed`, `pending`, `rejected`); dispatched input alone never proves business completion without observation or `expectEffect` |
| Observation budget | 观察预算 | A limit on the size of a single read; 64 KiB by default in the Lazy preset |
| Cross-lane artifact bridge (`$artifact:<id>`) & `$snippet:` | 跨端产物桥与 `$snippet:` | Session-scoped handoff tokens between desktop and browser: `$artifact:<id>` transfers files verified by second-pass TOCTOU and streaming SHA-256 checks (up to 256 MiB, blocking 45 executable/script/macro extensions); `$snippet:snp_<8hex>` passes up to 256 KiB of structured data bidirectionally while inheriting CaMeL taint |
| RoleKV compaction | RoleKV 压缩 | DSH host 3-tier context compaction (keeping the 6 newest evidence items, folding older items into `<= 560`-char non-sensitive digests, and folding temporary screenshots on quantized `stride = 6` boundaries) to stabilize prompt-cache prefixes |

## Work modes

| Term | Chinese | Meaning |
|---|---|---|
| Low disruption | 少打扰 | The default work mode. Works in the background and only briefly borrows the mouse and keyboard when it must |
| Hidden desktop | 后台桌面 | In Low disruption, the invisible desktop where apps launched by the plugin run |
| Foreground | 前台操作 | Full use of the mouse and keyboard; the fastest and steadiest mode |
| Virtual machine | 虚拟机 | Working inside Hyper-V, Windows Sandbox, VirtualBox or a remote Windows |
| Windows Sandbox (WSB) | Windows 沙盒 | The disposable virtual desktop built into Windows, cleared when it closes |
| WinRM | Windows Remote Management | Windows' remote management protocol, used to connect to a remote Windows (experimental) |

## Cues, handoffs, and stopping

| Term | Chinese | Meaning |
|---|---|---|
| Takeover cues | 接管提示 | While using your mouse and keyboard: a softer glow on the screen edges, a compact takeover capsule and the pointer |
| Progress overlay | 思考与操作浮窗 | A semi-transparent window in a screen corner showing the current step summary and lane status |
| Human handoff & Privacy Curtain | 人工交接与隐私幕布 | Detaches login, OTP, CAPTCHA, and payment waits from the 90-second tool timeout (`HandoffStore`) while activating the Privacy Curtain to pause screenshots, reads, and recording; resuming requires a read-only `resuming_verify` check before writing again |
| Keep PC awake | 长任务防休眠 | Optional setting (`preventSleepDuringTasks`, off by default) that uses `ES_SYSTEM_REQUIRED` to keep Windows awake while active tasks run without forcing the display on |
| Task list | 任务清单 | This turn's task progress shown in the chat, in **Plan** or **Auto** mode |
| Corner failsafe | 角落急停 | Resting the mouse in the top-left corner of the screen for 500 ms refuses further foreground input |

## Browser

| Term | Chinese | Meaning |
|---|---|---|
| Browser lane | 浏览器通道 | The plugin's path for reading and writing web pages directly, without screenshots and coordinates |
| Your browser | 本地浏览器 | Your own Edge, Chrome, Firefox (142+), or portable browser such as Chrome++ |
| Computer Use Win Browser Connector 0.2.0 / sidebar | Computer Use Win 浏览器连接扩展 0.2.0 / 侧栏 | The extension connecting to local Edge, Chrome, and Firefox 142+ (Edge Add-ons `0.2.0` and [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) `0.2.0`—Gecko ID `computer-use-win@computeruse.win`, with signed `.xpi` offline install and unsigned ZIP/`about:debugging` for temporary debugging only—are live; Chrome Web Store `0.2.0` is in review with `0.1.2` served). Chrome/Edge ships a 4-tab sidebar (**Live Tasks / Recording / Library / Access & Diagnostics**) and Level-4 PageOps; Firefox ships a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**, hiding Recording) with `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` disclosures. Both support `Ctrl+K` search, task-scoped tab borrowing (up to 20 tabs), and the multi-client Named Pipe Broker |
| Trusted sites | 受信常用站点 | The third extension `0.2.0` access tier (alongside **Strict** and **Balanced**): skips low-risk read prompts only for exact HTTPS domains you explicitly add, while keeping Class A/B gates active |
| Same-origin session grant (`#178`) | 同源会话授权（`#178`） | The **Allow this site (session)** button in extension `0.2.0` (Balanced and Trusted sites modes): in-memory only, auto-detaches after up to 30 minutes or on cross-origin navigation, covers same-origin tabs for that exact origin, never grants close rights on user tabs, and keeps Class A/B gates intact |
| DSH browser | DSH 专用浏览器 | A browser the plugin starts separately, with a DSH-blue window frame |
| Headless | 无头模式 | The browser runs in the background without a window |
| Keep sign-ins | 保留网站登录 | Lets the DSH browser remember sign-ins |
| Remote debugging | 远程调试连接 | A fallback for connecting your browser when the extension can't be installed |
| Native Messaging | Native Messaging | The mechanism browser extensions use to talk to local programs; the extension connects to the plugin through it |
| CDP | Chrome DevTools Protocol | The debugging protocol of Chrome and Edge |
| WebDriver BiDi | WebDriver BiDi | A standard browser automation protocol; the plugin uses it for experimental headless Firefox |

## Tools, settings, and safety

| Term | Chinese | Meaning |
|---|---|---|
| Scene presets | 场景预设 | Three quick profiles at the top of Settings—**Daily collaboration (Default)** / **Fast foreground** / **Privacy isolated**—showing a diff preview before applying and never altering extension-side access tiers |
| Compact / Full | 精简 / 完整 | Settings view density toggle stored in frontend `localStorage` to hide or reveal advanced options |
| Tool loading preset | 工具加载方案 | All, Lite, Lazy or Custom: which tools load at start |
| Lazy | 懒启动 | Loads only the management tool at start and the rest on demand |
| Show in chat / New chat | 对话时开关 / 新对话默认 | In v0.7.1, the former chat switch splits into two cards in the 2×2 illustrated **Main switches**: **Show in chat** controls the neutral composer button (hide via **Hide composer button…** in its menu, restore here anytime; switches **CUWin Plugin** / **DSH Official** and Desktop/Browser lanes), and **New chat** sets the initial state (**Last used** by default with a one-time upgrade migration, or **Always off**) |
| Connection check | 自动检测 | Persistent status bar at the top of Settings showing live desktop and browser extension connection status (green/gray/red dots) with a manual recheck button |
| Connection Doctor | 连接体检（Doctor） | Four read-only checks (**Desktop service & permissions**, **Local extension bridge**, **Browser extension**, **Target page connectivity**; Layer 2 retains boolean elevation status and redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED`) plus 8 whitelisted fix actions, a WSL2 diagnostic card, `#180` redacted SID guidance, and **Copy summary** |
| Replay Report | 回合报告 | Self-contained offline HTML report generated by **Export Replay Report**, with zero external URLs and strict CSP, showing dual-lane `v7` status, Privacy Curtain placeholders, cross-lane artifact handoffs, and 60+ error guides |
| CaMeL taint & memory firewall | CaMeL 污点与记忆防火墙 | Session- and turn-scoped information-flow taint ledger (`taintLedger`) tracking cross-origin, multi-hop, and external desktop OCR taint to gate risky writes (`WCU_TAINT_ESCALATION_APPROVAL`, `WCU_CONFIDENTIAL_PUBLIC_SINK_APPROVAL`); tainted sessions also require explicit approval before saving notes or workflows (`WCU_MEMORY_WRITE_APPROVAL`) |
| Approval | 批准 | A confirmation DSH shows before a sensitive action, valid for that one call only |
| Full access | 完全权限 | A DSH permission preset; from v0.7.0, core `hardGate` safeguards and CaMeL taint blocks stay enforced even under Full Access |
| Diagnostics TXT | 诊断 TXT | The redacted diagnostics file exported by **Report a problem** on the settings page |

## Workflows and learning

| Term | Chinese | Meaning |
|---|---|---|
| Saved workflow | 固定工作流 | A saved procedure you can replay with one sentence; v2 workflows support one-click redacted **Save as Workflow**, 7-tier `SelectorBundle` locators, and controlled self-healing strictly on read-only navigation steps (never on write or risky steps) |
| Site recipes | 站点配方 | Script-free, pure-JSON local site rules (7 built-in read-only public sites) with hot reload, warm tab reuse, and exact origin/path-segment checks for cold-start recall |
| Draft | 草稿 | A recorded, one-click saved, or imported workflow not yet confirmed and promoted |
| Needs recheck | 待复验 | A workflow that met a changed page or drifted write step during replay and pauses for your confirmation |
| Learning | 自我学习 | Writing down what worked so the plugin uses it next time |
| Learning note | 经验 | A short note kept per app or site |

## Related pages

[Quick Start](Quick-Start) · [FAQ](FAQ)
