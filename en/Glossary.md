[简体中文](术语表) | **English**

Authoritative terminology used across this wiki, DSH settings, the standalone local Web Settings UI, and the browser extensions, grouped by topic.

## Basics

| Term | Chinese | Meaning |
|---|---|---|
| Computer Use Win | Computer Use Win | Product brand name, official site [computeruse.win](https://computeruse.win/), published on npm as `dsh-computer-use-win`; never replaced with the package name, legacy shorthand, or "Windows Computer Use" |
| DSH | DeepSeek Harness | The host program this plugin runs in: the DSH Desktop app, or `dsh web` started from a command line |
| Computer Use | 电脑操控 | Letting AI operate programs and web pages on the computer; also the name of this plugin's page in DSH settings |
| CUWin Plugin / DSH Official | CUWin 插件 / DSH 官方 | Starting with DSH `0.3.0-rc.3` (through `0.3.0-rc.5`), each chat activates **either** **CUWin Plugin** **or** **DSH Official**—never both simultaneously. Switching hides the other engine's tools and prompt without altering official settings |
| Harness (AI client) | Harness（AI 客户端） | Any Windows AI client connecting to **Computer Use Win** over local `stdio` MCP alongside **DeepSeek Harness** (22 built-in presets including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, and Qoder, plus any MCP client), referenced in **Configure other AI clients** or configured on demand with bundled `wcu-install` (dormant by default) |
| Local Web Settings UI (`wcu-settings web`) | 本机 Web 设置页（`wcu-settings web`） | On-demand `127.0.0.1` web UI started via `wcu-settings web --harness <id>` for standalone harnesses; provides **Environment check**, work mode and tool loading controls, stop-shortcut recording, and per-harness settings, confirms **Local settings saved**, and exits automatically when idle |
| MCP | Model Context Protocol | The standard protocol AI uses to call external tools. This plugin is an MCP server |
| MCP bridge | MCP 桥 | DSH's official `@deepseek-ai/dsh-mcp-client`, which connects the plugin's tools to DSH |
| `wincu` | — | The plugin's internal protocol and config identifier: tool prefix `mcp__wincu__`, chat command `/wincu`, engine key `desktopEngine: "wincu"`; product brand is **Computer Use Win**, while **CUWin Plugin** is reserved for the DSH Desktop composer toggle and engine label |
| Profile | profile | A DSH configuration set: `desktop` for the desktop app, `web` for the web version. The plugin works in the profile it is installed in |
| Plugin data folder | 插件数据目录 | `%USERPROFILE%\.dsh\dsh-computer-use-win` by default; holds browser profiles, workflows, and task notes. Standalone harnesses isolate data under `harnesses\<id>` via `WCU_HARNESS_ID` |

## Observing and acting

| Term | Chinese | Meaning |
|---|---|---|
| UI Automation (UIA) | UI 自动化（UIA） | The Windows accessibility interface the plugin uses to read controls and operate buttons and input boxes |
| Control tree | 控件树 | The hierarchy of all controls in a window (accessibility tree) |
| OCR | 文字识别 | Optical character recognition. The plugin uses built-in Windows WinRT OCR (reading Raw BGRA buffers directly from v0.7.0) |
| Local icon detection | 本机识别图标 | An optional feature that recognizes toolbar icons with a local OmniParser model |
| Pixel coordinate grid (`grid: "coords"`) | 像素坐标标尺网格（`grid: "coords"`） | Opt-in translucent pixel-coordinate ruler overlay for pure-bitmap windows (VMware, Hyper-V, VirtualBox, RDP, VNC) and browser screenshots (`#165`), supporting multi-monitor negative coordinates and zoomed crops while skipping password fields and staying out of OCR |
| Element action | 控件操作 | Acting on a control by its ID rather than screen coordinates; most can run in the background |
| Sent / observed (`v7` outcomes) | 已发送 / 已确认（四态回执） | How much a result proves. From v0.7.0, actions return unified four-state outcomes (`confirmed`, `unconfirmed`, `pending`, `rejected`); dispatched input alone never proves business completion without observation or `expectEffect` |
| Observation budget | 观察预算 | A limit on the size of a single read; 64 KiB by default in the **On demand** (`lazy`) tool loading preset |
| Cross-lane artifact bridge (`$artifact:<id>`) & `$snippet:` | 跨端产物桥（`$artifact:<id>`）与 `$snippet:` | Session-scoped handoff tokens between desktop and browser: `$artifact:<id>` transfers files verified by second-pass TOCTOU and streaming SHA-256 checks (up to 256 MiB, blocking 45 executable/script/macro extensions), shown in offline Replay Reports as **Transferred files** and **File verified**; `$snippet:snp_<8hex>` passes up to 256 KiB of structured data bidirectionally while inheriting CaMeL taint |
| RoleKV compaction | RoleKV 压缩 | DSH host 3-tier context compaction (keeping the 6 newest evidence items, folding older items into `<= 560`-char non-sensitive digests, and folding temporary screenshots on quantized `stride = 6` boundaries) to stabilize prompt-cache prefixes |

## Work mode and tools

| Term | Chinese | Meaning |
|---|---|---|
| Work mode and tools | 工作方式与工具 | Core Settings section (short title: **Control settings**) grouping **Desktop mode** and **Tool loading** |
| Desktop mode | 桌面模式 | The three desktop execution modes: **Low disruption**, **Foreground**, and **Virtual machine** |
| Low disruption | 少打扰 | The default desktop mode. Works in the background and only briefly borrows the mouse and keyboard when it must |
| Hidden desktop | 后台桌面 | In Low disruption mode, the invisible desktop where apps launched by the plugin run |
| Foreground | 前台操作 | Full use of the mouse and keyboard; the fastest and steadiest mode |
| Virtual machine | 虚拟机 | Working inside Hyper-V, Windows Sandbox, VirtualBox, or a remote Windows |
| Windows Sandbox (WSB) | Windows 沙盒（WSB） | The disposable virtual desktop built into Windows, cleared when it closes |
| WinRM | Windows Remote Management | Windows' remote management protocol, used to connect to a remote Windows (experimental) |
| Tool loading | 工具加载 | Controls which tools load at startup: **All** (`all`), **Essentials** (`lite`), **On demand** (`lazy`—loads only the management tool at startup and the rest on demand), or **Custom** (`custom`) |

## Cues, handoffs, and stopping

| Term | Chinese | Meaning |
|---|---|---|
| Takeover cues | 接管提示 | While using your mouse and keyboard: a softer glow on the screen edges, a compact takeover capsule, and the pointer |
| Progress overlay | 进度浮窗 | A semi-transparent window in a screen corner showing the current step summary and lane status; supports **Lock overlay** (click through the overlay when locked) and opacity adjustment (higher values make the overlay more opaque). AI summaries use additional model requests |
| Stop shortcut | 停止快捷键 | Keyboard shortcut to stop foreground desktop actions (default `Esc`), customizable in Settings or the local Web Settings UI |
| Keep PC awake during tasks | 任务期间防止睡眠 | Optional setting (`preventSleepDuringTasks`, off by default) that uses `ES_SYSTEM_REQUIRED` to keep Windows awake while active tasks run without forcing the display on |
| Human handoff & Privacy curtain | 人工交接与隐私幕布 | Detaches login, OTP, CAPTCHA, and payment waits from the 90-second tool timeout (`HandoffStore`) with **Pause and take over**, **I'm done, continue**, **Confirm and run once**, and **Stop task** controls while turning on the **Privacy curtain** to pause page reading, screenshots, and activity history; resuming checks the result read-only (`resuming_verify`) without resubmitting |
| Task list | 任务清单 | This turn's task progress shown in the chat, in **Plan** or **Auto** mode |
| Corner failsafe | 角落急停 | Resting the mouse in the top-left corner of the screen for 500 ms refuses further foreground input |

## Browser

| Term | Chinese | Meaning |
|---|---|---|
| Browser lane | 浏览器通道 | The plugin's path for reading and writing web pages directly, without screenshots and coordinates |
| Local browser | 本地浏览器 | Your own Edge, Chrome, Firefox (142+), or portable browser such as Chrome++ |
| Computer Use Win Browser Connector | Computer Use Win 浏览器连接扩展 | The extension connecting to local Edge, Chrome, Brave, and Firefox 142+ (shortened to **Browser Connector** in context). **`0.2.1` (zero new permissions, adding boolean `leasedElsewhere` tab status for `v0.7.3+`) is live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** (Gecko ID `computer-use-win@computeruse.win`, with signed `.xpi` offline install and unsigned ZIP/`about:debugging` for temporary debugging only) and **rolling out on Edge Add-ons and the Chrome Web Store** (where `0.2.0` remains compatible with `v0.7.3`). Chrome/Edge ships a 4-tab sidebar, Level-4 PageOps, and the opt-in Activity history dashboard (`#189`); Firefox ships a 3-tab sidebar (without demo recording) with `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` disclosures. Both support `Ctrl+K` search, task-scoped tab borrowing (up to 20 tabs), **Read-only / Read and write / Revoke access / Revoke all access** (for borrowed tabs only), and the multi-client Named Pipe Broker |
| Extension access tiers | 扩展权限三档 | The three extension `0.2.0` access tiers: **Strict single-tab**, **Balanced borrow**, and **Trusted sites** (skips low-risk read prompts only for exact HTTPS domains you explicitly add, while keeping Class A/B gates active) |
| Same-origin session grant (`#178`) | 同源会话授权（`#178`） | The **Allow this site (session)** option in extension `0.2.0` (Balanced borrow and Trusted sites modes): in-memory only, allows the active client to read/write open and newly opened tabs and download files under that exact origin for up to 30 minutes (requiring re-approval after stop, disconnect, or cross-origin navigation), never grants close rights on user tabs, and keeps Class A/B gates intact |
| Demo recording | 示范录制 | Recording user steps in the Chrome/Edge extension to create a workflow draft (**Start recording / Stop recording**), distinct from **Activity history** |
| Activity history | 操作记录 | Extension toggle (**Turn on activity history / Turn off activity history**) that records task activity; automatically pauses while the **Privacy curtain** is on |
| Stop all actions in this browser | 停止此浏览器的全部操作 | Global stop control inside the extension (compact label: **Stop all actions**), immediately halting all automation in the current browser |
| Connection locked / Unlock connection | 连接已锁定 / 解除连接锁定 | Locked state (`USER_CANCELED_LOCKED` / `dsh.sess.canceledLock`) entered after stopping browser control or clicking **Cancel** on the debugging bar; click **Unlock connection** in the extension to resume |
| Dedicated DSH browser | DSH 专用浏览器 | A browser the plugin starts separately, with a DSH-blue window frame (shortened to **Dedicated browser** in the standalone Web Settings UI); visibility is controlled by **Show dedicated browser window** |
| Headless | 无头模式 | The browser runs in the background without a window |
| Keep sign-ins | 保留网站登录 | Lets the dedicated DSH browser remember sign-ins; use **Clear list** in Settings to clear the selected-sites allowlist |
| Remote debugging | 远程调试连接 | A fallback for connecting a local browser when the extension can't be installed |
| Native Messaging | Native Messaging | The mechanism browser extensions use to talk to local programs; the extension connects to the plugin through it |
| CDP | Chrome DevTools Protocol | The debugging protocol of Chrome and Edge |
| WebDriver BiDi | WebDriver BiDi | A standard browser automation protocol; the plugin uses it for experimental headless Firefox in the dedicated DSH browser |

## Switches, diagnostics, and safety

| Term | Chinese | Meaning |
|---|---|---|
| Desktop control | 桌面操控 | Main switch controlling whether Windows desktop apps may be operated |
| Browser control | 浏览器操控 | Main switch controlling whether web pages may be operated via a local browser or the dedicated DSH browser |
| Show control button in chat / New chat | 在对话中显示操控按钮 / 新对话默认 | Two cards in the 2×2 illustrated **Main switches**: **Show control button in chat** controls the neutral composer button (hide via **Hide composer button…** in its menu, restore here anytime; switches **CUWin Plugin** / **DSH Official** and Desktop/Browser control), and **New chat** sets the initial state (**Last used** by default with a one-time upgrade migration, or **Always off**) |
| Common status labels | 通用状态词 | Unified runtime labels across all surfaces: **Not connected**, **Waiting for connection**, **Connected**, **Working**, **Paused**, **Off** (or **Status unavailable** when unreadable) |
| Service status | 服务状态 | Persistent status bar at the top of DSH Settings (**Refresh**, **Show details / Hide details**) reporting live desktop and browser extension connection status, expanding to the 4 layered checks |
| Connection diagnostics | 连接诊断 | Four read-only checks shown in non-settings diagnostics panels and `/wincu doctor` (1. **Desktop service & permissions**, 2. **Local extension connection**, 3. **Browser extension connection**, 4. **Tab status**; button: **Recheck**; Layer 2 retains boolean elevation status and Step 2 NTFS ACL denial details) plus deterministic L1–L4 upstream guidance with **Copy prompt for DSH** (`#224`), per-layer fix actions (including confirmed CUWin-only **Reset folder permissions** `#222` and **Clear stale browser connections**), a WSL2 diagnostic card, `#180` redacted SID guidance, and **Copy summary** |
| Environment check | 环境检查 | Static local checks shown in the standalone Web Settings UI (`wcu-settings web`) and `wcu-settings doctor` (**Recheck**, **Copy diagnostics**), verifying Node.js 22+, desktop component files, client settings, and optional extension connection files; multi-client configuration is checked separately by `wcu-install doctor` |
| Replay Report | 回合报告 | Self-contained offline HTML report generated by **Export Replay Report**, with zero external URLs and strict CSP, showing dual-lane `v7` status, **Privacy curtain** placeholders, **Transferred files** (**File verified**), **Unsaved changes**, and 60+ error guides |
| Page data (not instructions) | 网页数据（非指令） | Provenance badge marking text read from external web pages as ordinary page data rather than control instructions |
| CaMeL taint & memory firewall | CaMeL 污点与记忆防火墙 | Session- and turn-scoped information-flow taint ledger (`taintLedger`) tracking cross-origin, multi-hop, and external desktop OCR taint to gate risky writes (`WCU_TAINT_ESCALATION_APPROVAL`, `WCU_CONFIDENTIAL_PUBLIC_SINK_APPROVAL`); tainted sessions also require explicit approval before saving task notes or workflows (`WCU_MEMORY_WRITE_APPROVAL`) |
| Approval | 批准 | A confirmation DSH shows before a sensitive action, valid for that one call only |
| Full access | 完全权限 | A DSH permission preset; from v0.7.0, core `hardGate` safeguards and CaMeL taint blocks stay enforced even under Full Access |
| Diagnostics TXT | 诊断 TXT | The redacted diagnostics file exported by **Report a problem** on the settings page |

## Workflows and task notes

| Term | Chinese | Meaning |
|---|---|---|
| View notes and workflows | 查看经验与工作流 | Settings entry for managing task notes, workflows, and site recipes (`Settings → Computer Use → Advanced → View notes and workflows → Workflows & recipes`) |
| Workflows & recipes | 工作流与配方 | View for saved **workflows**, **workflow drafts**, and **site recipes**, supporting static **Check setup** (**Check recipe** on recipe cards) to verify steps and URLs |
| Workflow | 工作流 | A saved procedure you can replay with one sentence; create a **workflow draft** from a completed turn, review it, and click **Save workflow** (redacted automatically), with 7-tier `SelectorBundle` locators and controlled self-healing strictly on read-only navigation steps (never on write or risky steps) |
| Workflow draft | 工作流草稿 | A recorded, turn-generated, or imported workflow not yet reviewed and saved as an active workflow |
| Keywords | 关键词 | Phrases used to match and recall a saved workflow in chat |
| Site recipes | 站点配方 | Script-free, pure-JSON local site rules (7 built-in read-only public sites) with hot reload, warm tab reuse, and exact origin/path-segment checks for cold-start recall |
| Needs recheck | 待复验 | A workflow that met a changed page or drifted write step during replay and pauses for your confirmation |
| Task notes | 操作经验 | Short per-app or per-site notes of what worked, configurable as **Off / On request / Automatic** with a **Review frequency** setting |

## Related pages

[Quick Start](Quick-Start) · [FAQ](FAQ)
