[简体中文](版本与兼容性) | **English**

The current version is **v0.7.3** (2026-12-26), alongside the official website [computeruse.win](https://computeruse.win/) and **Computer Use Win Browser Connector `0.2.1`** (`0.2.1` live on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/); `0.2.1` under review on Microsoft Edge Add-ons and Chrome Web Store where `0.2.0` remains live and compatible). Details of each version are in [GitHub Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the [CHANGELOG](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/CHANGELOG.md).

## v0.7.3 (2026-12-26)

- **Same-Window Desktop Batch & Trusted Build Folders** (`#238`, `#240`, `#245`): `batch` now chains 1–20 steps inside one desktop window with `target.within` scoped lookups and `expect` readbacks (stopping immediately on ambiguity, unmet checks or new modal dialogs without rolling back completed steps). Non-elevated DSH users can authorize up to 8 dedicated output folders under **Settings → Computer Use → Advanced → Trusted build folders** for verified argument-free EXE launches in Full Access (revocable anytime, cleared on exit).
- **Per-Monitor HDR Detection & DXGI FP16 Tone Mapping** (`#235`, `#237`): distinguishes true Windows HDR displays from Win11 ACM SDR and reads FP16 frames on demand via DXGI `DuplicateOutput1` to tone-map confirmed HDR displays to sRGB (replacing only HDR regions in multi-monitor captures), with fresh privacy-curtain, credential-window and topology checks across capture stages.
- **System Tray Icons, Desktop QQ Taint Isolation & Non-Default Official Firefox** (`#241`–`#244`, `#246`, `#247`): exempts verified Windows system tray icon default `invoke` from colon-triggered executable approvals, clarifies no-popup `effectivePolicy: 'never'` refusals, adds context-guarded desktop QQ/QQNT alias recognition with numeric per-turn taint isolation, and adds read-only `HKLM`/`HKCU` registry detection for official Firefox installed in non-default local drive folders (such as `D:\Firefox`).
- **DSH `0.3.0-rc.5` Compatibility & Browser Connector `0.2.1` Tab Status** (`#239`, `#248`, `#249`): adds DSH `0.3.0-rc.5` to the 11-host CI matrix, defers cold-start browser bridge swaps until in-flight MCP calls finish, stabilizes chat task labels and `health` plan isolation, and ships **Browser Connector `0.2.1`** (zero new browser permissions) with boolean `leasedElsewhere` cross-session tab status, bidirectional `0.2.0` broker compatibility, sanitized `TAB_LEASED_BY_OTHER_SESSION` errors, hardened `rowClicks` list progress, and explicit `0.2.0 → 0.2.1` unpacked reloads.

## v0.7.2 (2026-12-22)

- **DSH `0.3.0-rc.4` Support, Native Controls & Segmented Default Engine** (`#205`, `#229`, `#233`): adapts to DSH `0.3.0-rc.4` (10 tested DSH host versions in CI), adopts native DSH settings controls with improved dialog contrast, removes legacy scene presets/density toggles (`#215`), adds a segmented **Default control engine** switcher, and invalidates Doctor caches immediately when settings apply.
- **One-Click Plugin Updates & Searchable A–Z 22-Client Picker** (`#199`, `#230`): clicking title-bar **Update** now installs immediately in one click with the **Auto-update** CTA moved to the progress card and completion dialog; **Configure other AI clients** (`22 presets · Any MCP`) gains an alphabetical searchable picker.
- **L1–L4 Service Status, Copy Prompt for DSH & Confirmed ACL Reset** (`#208`, `#219`, `#220`, `#222`, `#224`, `#225`, `#227`): creates new plugin data folders with an atomic private DACL, surfaces Step 2 NTFS ACL denial details, adds deterministic L1–L4 upstream guidance with static allowlisted **Copy prompt for DSH** buttons, synchronizes Firefox connection diagnostics, separates extension install guides from remote debugging preferences (`#226`), and provides a confirmed CUWin-only **Reset folder permissions** action (never touching parent `AppData` or user profile folders).
- **Brave, Chrome++, Standalone Web Settings Recovery, Physical Esc & Bundled Activity History** (`#189`, `#195`/`#196`, `#197`/`#198`, `#201`, `#228`): registers Brave native host under Chrome's HKCU key, detects Chrome++ `version-<arch>.dll` setdll builds, adds safe corrupt-config backup/recovery and owner ACL gating to standalone `wcu-settings web`, adds an opt-in **Ignore injected Esc** (`physicalEscOnly`) switch, and bundles the Chromium extension **Activity history** view in `browser-extension\` for developer mode (store extensions remain live at `0.2.0` across Edge, Chrome, and Firefox).

## v0.7.1 (2026-12-17)

- **Firefox 142+ MV3 Computer Use Win Browser Connector `0.2.0`** (`#186`, Gecko ID `computer-use-win@computeruse.win`): adds native messaging host registration (`com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts`), lazy-loaded `mcp/browser-firefox-extension.mjs` (`transport: "webext"`), custom `firefox.exe` detection, read-only profile `extensions.json` checks, and a BiDi `<output>` role fix. Ships a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**; demo recording hidden on Firefox) and declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` disclosures. **Live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** and also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) for persistent offline install (unsigned ZIP packages / `about:debugging` are for temporary debugging only).
- **Settings UI and Hideable Composer Button** (`#190`, `#191`): replaces the composer entry with a neutral hideable button (**Hide composer button…** in its menu; restorable under **Settings → Computer Use → Main switches → Show control button in chat**); splits the switch into a chat-button visibility switch and **New chat** (**Last used** by default with a one-time upgrade migration, or **Always off**); arranges **Main switches** in a 2×2 illustrated layout; adds a persistent top connection status bar and monochrome outline repo sidebar icon; renames the bottom card to **Configure other AI clients**; and adds a soft-blue title-bar **Update** button opening an equal-width **Enable Auto-update** / **Update now** menu (`v0.7.1` also adjusted its quick presets at release).
- **Elevated Named Pipe Same-User Access Fix** (`#187`, `#188`): appends only the minimal current-user client read/write ACE `0x0012019B` on elevated primary named pipes (excluding instance creation, `DELETE`, `WRITE_DAC`, and `WRITE_OWNER`, and never granting `Everyone`/`Anonymous` write); standard non-elevated servers short-circuit. **Connection diagnostics** (`/wincu doctor` and Settings **Service status → Show details**) Layer 2 retains boolean elevation status and surfaces redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED`.

## Compatibility

| Item | Requirement |
|---|---|
| System | Windows 10 / 11; `dsh web` running inside WSL can also drive the Windows desktop |
| DeepSeek Harness (DSH) | `>=0.1.0-0` (v0.7.0+ adapts to DSH `0.3.0-rc.3`–`0.3.0-rc.5` with per-chat mutually exclusive **CUWin Plugin** / **DSH Official** switching) |
| Other AI clients (Harnesses) | Single npm package `dsh-computer-use-win` provides `wcu-mcp`, `wcu-settings`, and on-demand `wcu-install` (strictly dormant by default) for **DeepSeek Harness** plus 22 built-in Windows AI client presets (including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder) and any MCP client |
| Node.js | 22 or newer (DSH Desktop ships its own runtime; no separate install) |
| PowerShell | Built-in Windows PowerShell 5.1 (CI also verifies PowerShell 7 / `pwsh.exe`) |

CI runs 27 jobs in total: compatibility and approval checks across these 11 DSH host versions, plus 16 parallel desktop regression shards (8 shards each on `powershell.exe` and `pwsh.exe`):

`0.1.0-rc.6` · `0.1.0-rc.7` · `0.2.1-rc.2` · `0.2.2-rc.1` · `0.2.2-rc.3` · `0.2.2-rc.5` · `0.3.0-alpha.1` · `0.3.0-rc.2` · `0.3.0-rc.3` · `0.3.0-rc.4` · `0.3.0-rc.5`

### Browser extension

| Extension source | Plugin version needed | Store status |
|---|---|---|
| Microsoft Edge Add-ons | 0.6.7 or later | **`0.2.1` under review** (`0.2.0` live and compatible with `v0.7.3`; auto-updates to `0.2.1` upon approval) |
| Chrome Web Store, developer mode | 0.6.6 or later | **`0.2.1` submitted for review** (`0.2.0` live and compatible with `v0.7.3`; offline ZIP at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`; bundled `extension\` developer-mode folder in `v0.7.3` ships `0.2.1` with `#189` Activity history and `leasedElsewhere`) |
| Firefox 142+ (MV3 add-on) | 0.7.1 or later | **`0.2.1` is live** on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (Gecko ID `computer-use-win@computeruse.win`) and available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for persistent offline install; unsigned ZIP / `about:debugging` is for temporary debugging only; `v0.7.3` also detects official Firefox in non-default local drive folders (`#246`/`#247`); the dedicated browser keeps the experimental headless Firefox WebDriver BiDi lane |

Existing **0.1.2** installations remain compatible for basic single-client control and web workflow recording (0.1.1 returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`). Multi-client Named Pipe Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` on `0.1.2`, and task-scoped tab borrowing (`browser_borrow` / `browser_return`) returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`; 3-tier access modes (**Strict single-tab / Balanced borrow / Trusted sites**), **Allow this site (session)** (`#178`), the sidebar (4 tabs on Chrome/Edge; 3 tabs on Firefox with demo recording hidden), and Level-4 PageOps require **Computer Use Win Browser Connector `0.2.0`**. Reading and writing cross-site iframes needs Chrome 125 or later.

## Known version issues

| Situation | Effect | Fix |
|---|---|---|
| DSH `0.3.0-rc.3`–`0.3.0-rc.5` built-in **Chat** preset | Allows web search only; computer use tools are not exposed in this preset | Switch the chat to a standard / agent mode before turning on Computer Use |
| Plugin `v0.7.0` or earlier running elevated with a standard-privilege browser extension | Extension host hits `EACCES` / `PIPE_ACCESS_DENIED` connecting to the primary named pipe ([#187](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/187)) | Upgrade to `v0.7.1` or later ([#188](https://github.com/Yu-tao-Li/dsh-computer-use-win/pull/188)) |
| Plugin `v0.7.0+` with an older `0.1.2` Chrome/Edge extension | Basic single-client control works; multi-client Broker reuse returns `EXTENSION_UPGRADE_REQUIRED`, and `browser_borrow` / `browser_return` return `BROWSER_EXTENSION_UPGRADE_REQUIRED` | Update to **`0.2.0`** from Edge Add-ons or Chrome Web Store (both live), or load the bundled `browser-extension\` folder in developer mode |
| Plugin 0.6.10 with DSH 0.2.2-rc.5 | Task-note recall used a retired message source and failed at the start of a session ([#155](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/155)) | Upgrade to 0.6.11 or later |
| Upgrading from 0.6.10 to 0.6.11 | The old and new locks may conflict when both write the task note files | Fully quit the old DSH before upgrading, see [the upgrade notes](Workflows-and-Learning#historical-upgrade-note-0610--0611) |
| 0.6.4 and earlier | Updating from the settings page waits for the plugin market (24 hours after release) | Install the new version once from the terminal; after that you can update from the settings page on release day |

## Which version added what

| Feature | Version |
|---|---|
| On-demand tool loading (originally "Lazy loading") | 0.5.0 |
| Browser control first, Keep sign-ins | 0.5.2 |
| Firefox-family browsers (experimental) | 0.5.3 |
| Progress overlay, batch actions | 0.5.4 |
| Local hidden desktop, Hyper-V | 0.6.2 |
| Three desktop modes (Low disruption / Foreground / Virtual machine) | 0.6.3 |
| Remote Windows (WinRM, experimental) | 0.6.4 |
| Separate desktop and browser switches, Windows Sandbox, same-day updates from Settings | 0.6.5 |
| Browser extension, workflows and task notes, Auto-update switch | 0.6.6 |
| VirtualBox (works on Windows Home) | 0.6.7 |
| Local browser first, on-demand sandboxes | 0.6.8 |
| Web workflow recording, per-site sign-in isolation, WSL browser | 0.6.9 |
| Screen-corner failsafe, shared allowlist sign-ins | 0.6.10 |
| DSH 0.3 compatibility | 0.6.11 |
| DSH `0.3.0-rc.3` **CUWin Plugin / DSH Official** mutual exclusion (`#168`), single-package support for 22 Windows AI client presets (`wcu-mcp` / `wcu-settings` / on-demand `wcu-install` dormant by default, `#179`), Extension `0.2.0` & `#178` same-origin session grants, portable Chrome++ (`#159`), pixel coordinate grid `grid: "coords"` (`#165`), multi-column virtual list locators & `batch.collectObservations` (`#136`), private ACL SID diagnostics (`#180`), timeout-detached human handoffs, v2 workflows & site recipes, offline HTML replay reports, Desktop ↔ Browser `$artifact:` / `$snippet:` synergy, 30%+ smaller tool context | 0.7.0 |
| Firefox 142+ MV3 **Computer Use Win Browser Connector `0.2.0`** (`#186`, `computer-use-win@computeruse.win`), hideable neutral composer button & **New chat: Last used** with one-time migration (`#190`/`#191`), 2×2 illustrated Main switches, persistent top status bar, soft-blue title-bar **Update** menu, elevated named pipe same-user minimal ACE `0x0012019B` fix & Connection diagnostics Layer 2 privilege-mismatch guidance (`#187`/`#188`) | 0.7.1 |
| DSH `0.3.0-rc.4` support & native settings controls + segmented **Default control engine** (`#205`/`#229`/`#233`), one-click plugin update (`#199`), L1–L4 **Copy prompt for DSH** & confirmed CUWin-only NTFS **Reset folder permissions** (`#208`/`#219`/`#222`/`#224`/`#225`), Brave native host & Chrome++ setdll detection (`#195`/`#197`), searchable A–Z 22-client picker (`#230`), standalone `wcu-settings web` corrupt-config backup/recovery (`#228`), optional **Ignore injected Esc** (`#201`), bundled Chromium extension Activity history (`#189`, developer mode) | 0.7.2 |
| Same-window desktop `batch` (`#238`/`#245`), session-scoped **Trusted build folders** (`#240`/`#245`), per-monitor Windows HDR DXGI FP16 tone-mapped capture (`#235`/`#237`), verified tray icon invoke exemption & desktop QQ per-turn taint isolation (`#241`–`#244`), non-default official Firefox registry detection (`#246`/`#247`), DSH `0.3.0-rc.5` & non-interrupting cold-start browser switches (`#239`), Browser Connector `0.2.1` boolean `leasedElsewhere` cross-session tab status & sanitized `TAB_LEASED_BY_OTHER_SESSION` errors (`#249`) | 0.7.3 |

## Version history

| Version | Date | Highlights |
|---|---|---|
| [v0.7.3](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.7.3) | 2026-12-26 | Same-window desktop `batch` (1–20 steps, `#238`/`#245`) and session-scoped **Trusted build folders** (`#240`/`#245`); per-monitor HDR detection with DXGI FP16-to-sRGB tone mapping (`#235`/`#237`); verified system tray icon invoke exemption, clearer no-popup `never` messages, desktop QQ/QQNT alias and per-turn taint isolation (`#241`–`#244`); non-default official Firefox registry detection (`#246`/`#247`); DSH `0.3.0-rc.5` support and deferred cold-start browser bridge swaps (`#239`); stable chat task labels and `health` plan isolation; Browser Connector `0.2.1` boolean cross-session tab status (`leasedElsewhere`, Firefox live, Edge/Chrome under review), bidirectional `0.2.0` compatibility, sanitized `TAB_LEASED_BY_OTHER_SESSION` errors, hardened `rowClicks` progress and updated privacy notice (`#248`) |
| [v0.7.2](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.7.2) | 2026-12-22 | DSH `0.3.0-rc.4` support with native settings controls and segmented **Default control engine** (`#205`/`#229`/`#233`); one-click title-bar **Update** (`#199`); searchable A–Z picker for 22 AI clients (`#230`); L1–L4 deterministic upstream guidance with **Copy prompt for DSH** (`#224`), atomic private DACL on new data folders, and confirmed CUWin-only **Reset folder permissions** (`#208`/`#219`/`#222`/`#225`); separated extension install guides from remote debugging preferences (`#226`) and synced Firefox diagnostics (`#227`); Brave native host (`#197`/`#198`) and Chrome++ `version-<arch>.dll` detection (`#195`/`#196`); standalone `wcu-settings web` corrupt-config backup/recovery & owner ACL gating (`#228`); optional **Ignore injected Esc** (`#201`); bundled Chromium extension Activity history (`#189`, developer mode; store extensions remain live at `0.2.0` on Edge, Chrome, and Firefox) |
| [v0.7.1](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.7.1) | 2026-12-17 | Added Firefox 142+ MV3 **Computer Use Win Browser Connector `0.2.0`** (`#186`, Gecko ID `computer-use-win@computeruse.win`, `com.dsh.computer_use.firefox.json`, lazy-loaded `mcp/browser-firefox-extension.mjs`, custom `firefox.exe` detection, read-only `extensions.json` check, BiDi `<output>` role fix, 3-tab sidebar); updated composer entry to a neutral hideable button and split settings into **Show in chat** and **New chat** (**Last used** default with one-time upgrade migration, `#190`/`#191`), plus 2×2 illustrated Main switches, **Daily collaboration (Default)** / **Fast foreground** / **Privacy isolated** presets, persistent **Connection check** bar, monochrome outline sidebar icon, **Configure other AI clients** (`22 presets · Any MCP`), and soft-blue title-bar **Update** menu; fixed elevated primary named pipe `EACCES` for same-user standard-privilege extension hosts via minimal ACE `0x0012019B` and Doctor Layer 2 `PIPE_ACCESS_DENIED` redacted guidance (`#187`/`#188`) |
| [v0.7.0](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/tag/v0.7.0) | 2026-12-16 | DSH `0.3.0-rc.3` **CUWin Plugin / DSH Official** per-chat mutual exclusion (`#168`); single-package support for multiple Windows AI Harnesses via `wcu-mcp`, on-demand `wcu-install` (dormant by default), and local Web Settings UI `wcu-settings web` (`#179`); Browser Connector `0.2.0` (3-tier access modes, `#178` same-origin session grants, 4-tab side panel, multi-client Broker, tab borrowing); Chrome++ portable browser (`#159`), `grid: "coords"` ruler grid (`#165`), multi-column virtual lists & `batch.collectObservations` (`#136`), multi-conversation tab concurrency, `#180` ACL SID diagnostics; timeout-detached human handoffs, v2 workflows & site recipes, offline HTML replay reports, Desktop ↔ Browser `$artifact:` / `$snippet:` bridge, non-bypassable Full Access safety gates & CaMeL taint firewall, ~30%+ smaller tool context |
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
