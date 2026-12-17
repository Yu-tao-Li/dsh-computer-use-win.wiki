[简体中文](版本与兼容性) | **English**

The current version is **v0.7.0** (2026-12-16), released alongside the official website [computeruse.win](https://computeruse.win/) and Browser Connector `0.2.0`. Details of each version are in [GitHub Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/CHANGELOG.md).

## Compatibility

| Item | Requirement |
|---|---|
| System | Windows 10 / 11; `dsh web` running inside WSL can also drive the Windows desktop |
| DSH | `>=0.1.0-0` (v0.7.0 adapts to DSH `0.3.0-rc.3` with per-chat mutually exclusive **CUWin Plugin** / **DSH Official** switching) |
| Other AI clients (Harnesses) | Single npm package `dsh-computer-use-win` provides `wcu-mcp`, `wcu-settings`, and on-demand `wcu-install` (strictly dormant by default) for 22+ Windows AI Harnesses (Antigravity first) |
| Node.js | 22 or newer (DSH Desktop ships its own runtime; no separate install) |
| PowerShell | Built-in Windows PowerShell 5.1 (CI also verifies PowerShell 7 / `pwsh.exe`) |

CI runs 25 jobs in total: compatibility and approval checks across these 9 DSH host versions, plus 16 parallel desktop regression shards (8 shards each on `powershell.exe` and `pwsh.exe`):

`0.1.0-rc.6` · `0.1.0-rc.7` · `0.2.1-rc.2` · `0.2.2-rc.1` · `0.2.2-rc.3` · `0.2.2-rc.5` · `0.3.0-alpha.1` · `0.3.0-rc.2` · `0.3.0-rc.3`

### Browser extension

| Extension source | Plugin version needed | Store status |
|---|---|---|
| Chrome Web Store, developer mode | 0.6.6 or later | Store currently serves **0.1.2**; **0.2.0** is submitted for store review alongside v0.7.0 (available via store update once approved, or local unpacked install from the plugin folder) |
| Microsoft Edge Add-ons | 0.6.7 or later | Store currently serves **0.1.2**; **0.2.0** is submitted for store review alongside v0.7.0 |
| Firefox | No browser extension | DSH's dedicated browser supports the experimental headless Firefox WebDriver BiDi lane |

Existing **0.1.2** installations remain compatible for basic single-client control and web workflow recording (0.1.1 returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`). Multi-client Named Pipe Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` on `0.1.2`, and task-scoped tab borrowing (`browser_borrow` / `browser_return`) returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`; 3-tier access modes, **Allow this site (session)** (`#178`), the 4-tab side panel, and Level-4 PageOps require extension **0.2.0**. Reading and writing cross-site iframes needs Chrome 125 or later.

## Known version issues

| Situation | Effect | Fix |
|---|---|---|
| DSH `0.3.0-rc.3` built-in **Chat** preset | Allows web search only; computer use tools are not exposed in this preset | Switch the chat to a standard / agent mode before turning on Computer Use |
| Plugin `v0.7.0` with Browser Connector `0.1.2` | Basic single-client control works; multi-client Broker reuse returns `EXTENSION_UPGRADE_REQUIRED`, and `browser_borrow` / `browser_return` return `BROWSER_EXTENSION_UPGRADE_REQUIRED` | Update from Chrome Web Store / Edge Add-ons once `0.2.0` finishes store review, or load the unpacked `extension/` folder locally |
| Plugin 0.6.10 with DSH 0.2.2-rc.5 | Learning recall used a retired message source and failed at the start of a session ([#155](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/155)) | Upgrade to 0.6.11 or later |
| Upgrading from 0.6.10 to 0.6.11 | The old and new locks may conflict when both write the note files | Fully quit the old DSH before upgrading, see [the upgrade notes](Workflows-and-Learning#historical-upgrade-note-0610--0611) |
| 0.6.4 and earlier | Updating from the settings page waits for the plugin market (24 hours after release) | Install the new version once from the terminal; after that you can update from the settings page on release day |

## Which version added what

| Feature | Version |
|---|---|
| Lazy loading | 0.5.0 |
| Browser Use first, Keep sign-ins | 0.5.2 |
| Firefox-family browsers (experimental) | 0.5.3 |
| Progress overlay, batch actions | 0.5.4 |
| Local hidden desktop, Hyper-V | 0.6.2 |
| Three work modes | 0.6.3 |
| Remote Windows (WinRM, experimental) | 0.6.4 |
| Separate desktop and browser switches, Windows Sandbox, same-day updates from Settings | 0.6.5 |
| Browser extension, saved workflows and learning, Auto-update switch | 0.6.6 |
| VirtualBox (works on Windows Home) | 0.6.7 |
| Local browser first, on-demand sandboxes | 0.6.8 |
| Web workflow recording, per-site sign-in isolation, WSL browser | 0.6.9 |
| Screen-corner failsafe, shared allowlist sign-ins | 0.6.10 |
| DSH 0.3 compatibility | 0.6.11 |
| DSH `0.3.0-rc.3` **CUWin Plugin / DSH Official** mutual exclusion (`#168`), single-package support for 22+ Windows AI Harnesses (`wcu-mcp` / `wcu-settings` / on-demand `wcu-install` dormant by default, `#179`), Extension `0.2.0` & `#178` same-origin session grants, portable Chrome++ (`#159`), pixel coordinate grid `grid: "coords"` (`#165`), multi-column virtual list locators & `batch.collectObservations` (`#136`), private ACL SID diagnostics (`#180`), timeout-detached human handoffs, v2 workflows & site recipes, offline HTML replay reports, Desktop ↔ Browser `$artifact:` / `$snippet:` synergy, 30%+ smaller tool context | 0.7.0 |

## Version history

| Version | Date | Highlights |
|---|---|---|
| [v0.7.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.7.0) | 2026-12-16 | DSH `0.3.0-rc.3` **CUWin Plugin / DSH Official** per-chat mutual exclusion (`#168`); single-package support for 22+ Windows AI Harnesses via `wcu-mcp`, on-demand `wcu-install` (dormant by default), and local Web Settings UI `wcu-settings web` (`#179`); Browser Connector `0.2.0` (3-tier access modes, `#178` same-origin session grants, 4-tab side panel, multi-client Broker, tab borrowing); Chrome++ portable browser (`#159`), `grid: "coords"` ruler grid (`#165`), multi-column virtual lists & `batch.collectObservations` (`#136`), multi-conversation tab concurrency, `#180` ACL SID diagnostics; timeout-detached human handoffs, v2 workflows & site recipes, offline HTML replay reports, Desktop ↔ Browser `$artifact:` / `$snippet:` bridge, non-bypassable Full Access safety gates & CaMeL taint firewall, ~30%+ smaller tool context |
| [v0.6.11](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.11) | 2026-12-12 | DSH 0.3 and future compatibility, Session V4 recall fix, custom browser guide, OS-mutex experience lock and pipe diagnostics |
| [v0.6.10](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.10) | 2026-12-11 | Browser batch locators, shared allowlist SSO, corner failsafe, physical pixels, crash recovery and keypress `holdMs` |
| [v0.6.9](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.9) | 2026-12-10 | Browser workflow learning and extension 0.1.2, per-site sign-in isolation, WSL browser lane |
| [v0.6.8](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.8) | 2026-12-07 | Local browser first, clearer desktop control, on-demand sandboxes |
| [v0.6.7](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.7) | 2026-12-01 | VirtualBox VMs on Windows Home, plugin data moves with `.dsh`, browser extension 0.1.1 |
| [v0.6.6](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.6) | 2026-12-01 | Browser extension, saved workflows and learning, new chats off by default, self-healing control folder, portable browsers |
| [v0.6.5](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.5) | 2026-11-29 | Separate desktop and browser switches, Windows Sandbox, a reorganized settings page, high-DPI capture fix |
| [v0.6.4](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.4) | 2026-11-25 | Remote Windows for Windows Home (experimental), lighter by default, second-monitor and stuck-key fixes |
| [v0.6.3](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.3) | 2026-11-22 | Three work modes, update and restart in two clicks, cheaper observations |
| [v0.6.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.2) | 2026-11-21 | Local background desktop, Hyper-V desktop, browser and input fixes |
| [v0.6.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.1) | 2026-11-18 | Settings updates, problem reports, typing and browser fixes |
| [v0.6.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.6.0) | 2026-11-15 | Rebuilt after a full check-up: does more, fails less, asks before risky steps, simpler settings |
| [v0.5.7](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.7) | 2026-11-11 | OCR with short TEMP paths, input under WSL, summary status, background typing |
| [v0.5.6](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.6) | 2026-11-09 | History paging on DSH 0.1.5, OCR for small text, overlay in the DSH language |
| [v0.5.5](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.5) | 2026-11-05 | Overlay saves on DSH 0.2.2, batch's last step, long replies, temp folders |
| [v0.5.4](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.4) | 2026-11-04 | Progress overlay, batch actions, an already open browser, screenshots as files |
| [v0.5.3](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.3) | 2026-10-28 | Backend startup fix, `launch_app` and Firefox-family browsers |
| [v0.5.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.2) | 2026-10-25 | Browser Use first, less takeover and kept sign-ins |
| [v0.5.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.1) | 2026-10-24 | DSH-style settings, a redesigned takeover indicator and Lazy startup instructions |
| [v0.5.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.5.0) | 2026-10-19 | Lazy tool startup and wildcard batches |
| [v0.4.3](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.4.3) | 2026-10-18 | Desktop settings and operation feedback |
| [v0.4.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.4.2) | 2026-10-18 | Desktop settings and visible control feedback |
| [v0.4.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.4.1) | 2026-10-14 | DSH settings card and native health |
| [v0.4.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.4.0) | 2026-10-14 | Lite/Full modes and on-demand tools |
| [v0.3.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.3.1) | 2026-10-13 | Complete foreground captures and a clearer bilingual README |
| [v0.3.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.3.0) | 2026-10-13 | OCR fallback and action reliability |
| [v0.2.6](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.6) | 2026-10-13 | Cached UIA observation and activation diagnostics |
| [v0.2.5](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.5) | 2026-10-08 | CJK OCR query matching |
| [v0.2.4](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.4) | 2026-10-03 | Fixed MCP startup in the Electron Desktop app |
| [v0.2.3](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.3) | 2026-09-27 | Cancellation and worker isolation, window enumeration and input error fixes |
| [v0.2.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.2) | 2026-09-26 | Schemas aligned with the implementation: `ocr` query, `viewMode` semantics, activation on every path |
| [v0.2.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.2.1) | 2026-09-25 | Fixed window activation breaking maximized and snapped states |
| [v0.1.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.1.2) | 2026-08-17 | First release: Windows computer use for DeepSeek Harness |

## Updating

See [Installation and Updates](Installation-and-Updates#updating).
