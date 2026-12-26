[简体中文](设置详解) | **English**

Every option on **Settings → Computer Use** (`v0.7.3`, 2026-12-26; website [computeruse.win](https://computeruse.win/)), card by card, with defaults and when to use it. For standalone Windows AI clients (Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, and others), run `wcu-settings web --harness <id>` to open a matching local Web Settings UI. The repository document [Computer Use settings](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/computer-use-settings.md) has the full behavior of each option.

![Computer Use settings overview](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-overview-hd-en.png)

## Page layout

Open DSH **Settings** and click **Computer Use** (the item with the monochrome outline repository icon) on the left. The top bar shows a persistent **Service status** strip (**Show details / Hide details**, **Refresh**; expanding it opens 4-layer **Connection diagnostics**). Below it are six settings cards (**Main switches → Work mode and tools → Web and browser → Takeover cues and stopping → Updates → Advanced**) plus the standalone bottom **Configure other AI clients** card.

- **Changes save automatically**; there is no Save button. An action that is running is not affected: the page says the change takes effect after the current action. Browser-related changes also close an open Dedicated DSH browser; starting in `v0.7.3` (`#239`), cold-start browser setting switches defer MCP bridge replacement until in-flight tool calls complete rather than interrupting running calls.
- Each option's details sit behind an `ⓘ` icon; hover or click it to read them.
- To the right of the title are **Check for updates** and **Report a problem** (exports a diagnostics TXT, see [Reporting Issues](Reporting-Issues)). When a newer release is available, a soft-blue **Update** button appears in the title bar to install in one click (`#199`), with an **Auto-update** option in the progress card and completion dialog, alongside a new-version badge in the plugin list summary.
- **Restore defaults** at the bottom right: after you confirm, it clears the values you changed instead of writing the defaults again, so future default changes still reach you. It is greyed out when nothing differs from the defaults. Saved VM credentials, site sign-ins and per-chat choices are not affected.

### Top bar, quick command palette, and Connection diagnostics

- **Quick command palette (`Ctrl+Shift+K`)**: Press `Ctrl+Shift+K` anywhere in DSH (IME-composition safe) to run **Connection diagnostics**, pause or resume control, export the latest offline HTML turn report (**Export Replay Report**), open notes and workflows, or launch saved workflows.
- **Persistent Service status bar & 4-layer Connection diagnostics**: A persistent top **Service status** bar displays status dots (green: Connected; gray: Not connected or idle; red: Status unavailable) with **Refresh** and **Show details / Hide details**. Expanding it (as well as non-settings diagnostics panels and `/wincu doctor`) checks 4 layers live—**1. Desktop service & permissions**, **2. Local extension connection**, **3. Browser extension connection**, and **4. Tab status**—with **Recheck**, **Copy troubleshooting summary**, deterministic L1–L4 upstream guidance with static allowlisted **Copy prompt for DSH** buttons (`#224`), and per-layer fix actions (restart desktop service, restore control directory, repair local connection config, confirmed **Reset folder permissions**, register browser, view install instructions, open extension store, **Clear stale browser connections**, and recheck tab status):
  - **Four distinct check entry points**:
    - **Settings → Service status → Show details**: live service status and 4-layer Connection diagnostics inside DSH Settings (caches invalidate immediately when settings apply, `#229`; Firefox diagnostics stay synchronized, `#227`).
    - **`/wincu doctor`**: full **Connection diagnostics** in chat (uses zero model tokens).
    - **`wcu-settings doctor` & standalone Web UI "Environment check"**: static **Environment check** (Node.js version, desktop component files, settings, and extension connection files), separate from live browser connection status.
    - **`wcu-install doctor`**: checks MCP configuration status across standalone AI clients.
  - `v0.7.1` fixes same-user `EACCES` named-pipe denials between elevated primary servers and standard-privilege browser extension hosts (`#187`, `#188`) by appending only the minimal current-user client read/write ACE `0x0012019B` to elevated primary pipes (excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, and `WRITE_OWNER`, and never granting `Everyone`/`Anonymous` write access). Layer 2 (**Local extension connection**) retains boolean elevation status and surfaces redacted privilege-mismatch and Step 2 NTFS ACL denial details (`#208`, `#219`, `#220`).
  - **Copy troubleshooting summary** copies a redacted diagnostic summary with machine/domain/Entra account SIDs automatically redacted to `<sid>`.
  - On private-folder NTFS ACL errors (`storage_untrusted`, `#180`), diagnostics display read-only sanitized `[unresolved SID]` hints, manual `icacls` verification steps, and (in `v0.7.2`, `#222`, `#225`) an explicit, confirmation-gated **Reset folder permissions** action that tightens **only** the CUWin data folder itself to the current user, `SYSTEM`, and Administrators—never modifying parent `AppData` or user profile folders—and never runs automatically without your confirmation. New data folders are created with an atomic private DACL.
  - Under WSL2, diagnostics automatically show a **WSL2 Diagnostics** card reporting NAT vs. Mirrored networking, WSLg graphics readiness, and the Windows Named Pipe boundary, along with copyable setup guidance for the two recommended paths (see [Work Modes and VMs](Work-Modes-and-VMs#wsl2-environment)).

The "Key" column below is the field name in the configuration, which also appears in the diagnostics TXT and `wcu-settings`.

## Main switches

Arranged in a 2×2 illustrated layout (**Desktop control**, **Browser control**, **Show control button in chat**, and **New chat**); **Default control engine** appears only when DSH built-in CUA coexists or is selected.

| Option | Default | Key | Notes |
|---|---|---|---|
| Desktop control | On | `computerUseEnabled` | When off, desktop-only tools (`launch_app`, `ocr`, `move_window`) are hidden and desktop parameters are trimmed; the PowerShell desktop backend, takeover helper and VMs do not start, leaving only browser control. The desktop mode, takeover cue and stop shortcut settings below are disabled but keep their values. |
| Browser control | On | `browserEnabled` | When off, tools no longer expose `browserTab`, no browser process starts, and web calls return `WCU_BROWSER_DISABLED`. |
| Show control button in chat | On | `showChatControls` (and UI hide state) | Controls whether the neutral control button appears beside the chat composer across chats. Choosing **Hide composer button…** (`#190`) in its menu hides it without changing permissions or engine selection; restore it anytime under **Settings → Computer Use → Main switches → Show control button in chat**. |
| New chat | Last used | `chatDefault`, `chatDefaultSince` | **Last used** (default: starts on initially and remembers your last control state and engine for new chats without changing existing chats) or **Always off** (`chatDefault: off`, recording `chatDefaultSince` so existing chats keep their prior state). `v0.7.1` runs a one-time upgrade migration from legacy `off` / follow-global settings to **Last used**, preserving global permissions, hide preferences, and explicit per-chat choices, and never resetting later switches back to **Always off**. |
| Default control engine | CUWin Plugin (`wincu`) | `desktopEngine` | Shown as a segmented control when DSH built-in CUA coexists or is selected (`#205`, `#233`); chooses `wincu` (CUWin Plugin) or `official` (DSH Official) for new chats, switchable per chat from the composer button. |

### DSH `0.3.0-rc.5` mutual exclusion and permanent `/wincu` commands

DSH `0.3.0-rc.3` through `0.3.0-rc.5` enable built-in Computer Use by default. Within each chat, **CUWin Plugin** and **DSH Official** are **strictly mutually exclusive (choose one per chat)** and never run simultaneously:

- Clicking the neutral composer button opens the top-level **Computer Use** toggle (states: **On** / **Nothing selected** / **Off** / **Inactive**), the segmented **CUWin Plugin / DSH Official** switcher, and **Hide composer button…** (restorable under **Settings → Computer Use → Main switches → Show control button in chat**).
- Under **CUWin Plugin**, Desktop and Browser can be toggled independently. Turning off both sub-switches shows **Nothing selected** and **keeps the menu open** so either option can be turned back on directly. A prior-setup note appears only when verifiable local usage history exists.
- Selecting **CUWin Plugin** hides official `cua_run_code`/`cua` tools and strips the ~16.5 KB `computer-use:dsh-cua` system prompt section via `tools.guard` and `system-prompt/assemble` without editing official settings (uninstalling restores official CUA cleanly).
- Selecting **DSH Official** pauses and hides all plugin tools, prompts, task-note recall, and plugin-only quick actions while remembering the previous plugin control combination across reloads and restarts without escalating globally disabled controls; if official CUA is disabled, it displays **Inactive** instead of falling back to the plugin.
- **Exact scope of `WCU_ENGINE_BUSY`**: blocks only **overlapping cross-engine tool calls within the same chat session** while a call from the previous engine is still running. It does **not** lock the entire turn or prevent clicking the UI toggle.
- DSH `0.3.0`'s (`0.3.0-rc.3`–`0.3.0-rc.5`) built-in **Chat** preset allows web search only; use a standard or agent mode for Computer Use. A capability turned off globally cannot be enabled inside a chat.
- **Permanent `/wincu` local commands**: starting in `v0.7.0`, `/wincu` remains registered even when **Show control button in chat** is turned off, providing 6 local subcommands that consume zero model tokens: `/wincu status` (status and hibernation state), `/wincu doctor` (**Connection diagnostics**), `/wincu pause` (human handoff pause), `/wincu resume` (resume task), `/wincu workflows` (alias `wf`), and `/wincu save-workflow` (alias `save-wf`, creates a workflow draft from the session). With per-chat control active, `/wincu on|off|toggle|desktop|browser|engine` also switches per-chat controls (see [Usage Guide](Usage-Guide#per-chat-control-and-engine-selection)).

## Work mode and tools

| Option | Default | Key | Notes |
|---|---|---|---|
| Desktop mode | Low disruption | `desktopTarget` | Low disruption (`quiet`), Foreground (`fast`) or Virtual machine (`hyperv`). The differences and how to choose are in [Work Modes and VMs](Work-Modes-and-VMs). |
| Connection | Hyper-V | `vmBackend` | Shown with **Virtual machine**: Hyper-V, Windows Sandbox (WSB), VirtualBox (local), Remote Windows (WinRM, experimental). |
| Tool loading | All | `toolPreset`, `enabledTools` | All (`full`), Essentials (`lite`), On demand (`lazy`) or Custom (pick tools or groups). See [Tools Reference](Tools-Reference#loading-presets-and-context-budget). |
| Keep PC awake during tasks | Off | `preventSleepDuringTasks` | Calls `ES_SYSTEM_REQUIRED` while tasks run to prevent Windows system sleep (the display can still dim/sleep), restoring power policy immediately when tasks finish or stop. |

Switching presets keeps your custom list. The agent cannot turn back on a tool you turned off.

### Tool context budget (`v0.7.3`)

Exact serialized UTF-16 character counts from `docs/tool-context-sizes.json` (`v0.7.3`, not token estimates; actual token counts depend on the target model tokenizer):

| Mode | Tools | `tools/list` chars | `instructions` chars | Notes |
|---|---:|---:|---:|---|
| `full` (All) | 26 | 43,287 | 1,988 | Complete desktop + browser toolset (default) |
| `lite` (Essentials) | 12 | 24,253 | 1,988 | 11 common action tools + management entry |
| `lazy` (On demand) | 1 | 1,785 | 2,186 | Management entry only; calls `enable` on demand |
| `browserOnly` | 23 | 31,944 | 1,339 | Desktop control off; desktop tools and params trimmed |
| `browserOnlyLazy` | 1 | 1,493 | 1,533 | Browser only + On demand |
| `desktopOnly` | 26 | 38,651 | 1,155 | Browser control off; web parameters trimmed |
| `disabled` | 1 | 666 | 0 | Both controls off; management entry only, zero instructions |

## Web and browser

![Web and browser settings](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-browser-hd-en.png)

With **Browser control** on, web tasks use the browser first and can fall back to desktop control if enabled. With browser control off, DSH can still operate the browser window like any other app if desktop control is on. The legacy `browserFirst` preference no longer applies.

### Local browser (recommended)

| Option | Default | Key | Notes |
|---|---|---|---|
| Browser extension | On | `browserExtension` | Supports **Edge / Chrome / Firefox 142+** (Firefox MV3 add-on added in `v0.7.1`). Takes effect once **Computer Use Win Browser Connector** is installed; web tasks then run in your own browser first. Choose Edge, Chrome or Firefox under **Install in** to switch local instructions without saving a setting or restarting the dedicated browser. |
| Remote debugging | Off | `browserAttachUser`, `browserAttachApp` | Under **Remote debugging**, choose **Auto-detect**, **Edge** or **Chrome**. This also supports WSL2 mirrored networking. Every new connection must be allowed in the browser. |

**Browser Connector `0.2.1` availability and browser differences (zero new browser permissions)**:

- **Firefox 142+ (MV3, Gecko ID `computer-use-win@computeruse.win`)**: **`0.2.1` is live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** (also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for persistent offline install; unsigned ZIP / `about:debugging` temporary loading is for development/testing only). Registers `com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts` (starting in `v0.7.3`, official Firefox installed in non-default local drive folders such as `D:\Firefox` is detected automatically via read-only registry lookup `#246`/`#247`), declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`), adds boolean `leasedElsewhere` cross-session tab status (`#249`), and is distinct from experimental headless Firefox WebDriver BiDi under **Dedicated DSH browser**.
- **Microsoft Edge Add-ons & Chrome Web Store**: **`0.2.1`** is rolling out via store review (updating automatically once approved, adding `leasedElsewhere` and the opt-in `#189` Activity history dashboard); **`0.2.0` remains live and compatible with `v0.7.3`** (also installable on Brave; `v0.7.2` registers the Brave native host automatically under Chrome's HKCU key, `#197`/`#198`). Offline Chromium ZIP downloads are available at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`; the bundled `browser-extension\` developer-mode folder in `v0.7.3` includes `0.2.1` and supports explicit `0.2.0 → 0.2.1` popup reloads.

If an older `0.1.2` install is still present, it remains compatible for single-client control; the following features require **`0.2.0+`** (with boolean `leasedElsewhere` supported on `0.2.1` and bidirectionally on `v0.7.3` brokers for `0.2.0`):

- 3-tier access modes (**Strict single-tab / Balanced borrow / Trusted sites**) and **Allow this site (session)** (#178, an in-memory same-origin grant lasting up to 30 minutes that never grants close rights on user tabs).
- Extension **sidebar** (Chrome / Edge 4-tab side panel: **Live Tasks / Demo recording / Library / Access & Diagnostics**, including read-only inspection of page-provided tool metadata (`webMcpTools`, never auto-invoked) and `Ctrl+K` palette; Firefox 3-tab sidebar: **Live Tasks / Library / Access & Diagnostics** with Demo recording hidden), Privacy curtain, and Class A/B risk gates.
- Multi-client Named Pipe Primary/Secondary Broker session-isolated reuse (`0.1.2` returns `EXTENSION_UPGRADE_REQUIRED`) and task-scoped borrowing of up to 20 open tabs (`0.1.2` returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`).
- Popup **Reconnect now**, automatic Node-host fallback under Win11 Smart App Control, and on Chrome / Edge a **Connection locked** state when clicking **Cancel** in the debugging bar (cleared via **Unlock connection** in the extension menu).

### Dedicated DSH browser

| Option | Default | Key | Notes |
|---|---|---|---|
| Browser | Default | `browserApp` | Default (follows the Windows default browser; when that is not Edge or Chrome, uses an installed Chrome or Edge), Edge, Chrome, Firefox (experimental headless WebDriver BiDi) or Custom. |
| Browser path | Empty | `browserPath` | With **Custom**, the full `.exe` path of a Chromium-family browser (including **Chrome++ portable**, `#159` and `#195`/`#196` `version-<arch>.dll` setdll detection, with isolated launch flags and UNC-safe `Data` directory discovery) or Firefox-family browser. **Check** starts it once in the background and explains the result; Connection diagnostics can also register custom paths. |
| Show dedicated browser window | On | `browserVisible` | When off, the browser runs in the background without a window (headless). |
| Keep sign-ins | Off | `browserSignIn` | When on, sites you signed in to in the Dedicated DSH browser stay signed in (unsupported in WSL, returns `BROWSER_KEPT_PROFILE_UNSUPPORTED_IN_WSL`). |
| Keep scope | All sites | `browserSignInMode` | All sites (`all`) or Selected sites (`allowlist`). Firefox BiDi does not support site-allowlist isolation (`BROWSER_SIGNIN_ALLOWLIST_UNSUPPORTED_IN_FIREFOX`). |
| Site list | Empty | `browserSignInSites` | Shown with **Selected sites**; up to 64 HTTPS domains (validated against the Mozilla PSL; rejects raw IPs, plain HTTP, and public suffixes). Unlisted sites run in a separate temporary profile; removing a site never silently deletes disk data. |
| Domain match | Include subdomains | `browserSignInMatch` | Include subdomains (`subdomains`) or Exact domain only (`exact`). |
| Sign-in data | Isolated per site | `browserSignInIsolation` | Isolated per site (`isolated`): one persistent profile per site, never shared. Shared (`shared`): listed sites share one profile for OAuth/SSO sign-in redirects; data is cleared as a group. |

Tightening Keep sign-ins policies (turning the switch off, `all → allowlist`, `subdomains → exact`, `shared → isolated`, or removing a site) bypasses debounce to rebuild the bridge immediately and rejects browser calls with `WCU_BROWSER_SIGNIN_APPLYING` until the stricter policy is active. The same panel lists all kept profiles on disk and supports explicit deletion protected by a two-step single-use confirmation token. Usage and risks are covered in [Browser Use](Browser-Use#dedicated-dsh-browser).

## Takeover cues and stopping

![Takeover cues and stopping settings](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-controls-hd-en.png)

Since `v0.7.0`, DSH and all standalone clients share a **compact takeover capsule and softer screen edge glow**, and silent background browser `batch` runs no longer trigger the desktop border.

| Option | Default | Key | Notes |
|---|---|---|---|
| Edges and banner | On | `indicatorEnabled` | While DSH uses the mouse and keyboard, the screen edges glow softly and a compact takeover capsule appears. Follows the Windows theme and client language. |
| Highlight pointer | On | `cursorIndicatorEnabled` | Shows the DSH pointer: a dark soft triangle with a white outline and a blue glow. |
| Shrink DSH | On | `compactWindowEnabled` | Only in **Foreground** mode: the DSH main window shrinks to the top-right corner. |
| Progress overlay | On | `progressOverlayEnabled` | Semi-transparent corner progress window showing the current action summary and soft-pause control; **Adjust overlay** is at the top right of the card. |
| Task list | Plan | `taskListMode` | Plan (`plan`) or Auto (`auto`). |
| Stop shortcut | Esc | `stopShortcut` | Stops foreground desktop actions. Click **Add key** to record an extra stop key or chord, such as F8 or Ctrl+Alt+K; **Remove** clears it. |

> **Keep PC awake during tasks (`preventSleepDuringTasks`, off by default)**: placed at the bottom of the **Work mode and tools** card above; calls `ES_SYSTEM_REQUIRED` while tasks run to prevent Windows system sleep (allowing the display to sleep) and restores power policy immediately when tasks finish or stop.

### Soft pause, human handoff, and corner failsafe

- **Soft pause and human handoff**: Click **Pause and take over**, press `Pause`, or hover the native overlay pause zone for **300 ms** to pause cleanly without an error stop; also controllable via `/wincu pause`, `/wincu resume`, inline handoff cards, `HandoffDock`, the extension side panel, or `Ctrl+Shift+K`. Human handoffs detach from 90-second tool timeouts and turn on the **Privacy curtain** (pausing page reading and screenshots); after clicking **I'm done, continue**, the agent checks the result before submitting anything again.
- **Physical corner failsafe (`WCU_FAILSAFE`)**: Enabled by default (`WCU_FAILSAFE=0` disables it). Holding the physical mouse within 12 px of the virtual desktop's top-left corner for 500 ms refuses foreground physical input with an emergency stop until you move the pointer away, and forbids bypassing via background dispatch.
- **Standalone per-instance stop**: In non-DSH clients, clicking **Stop this instance** on the overlay or pressing `Pause` stops only that Computer Use Win instance without global broadcast (physical `Esc` remains global). Resume with `wcu-settings resume --harness <id> --pid <PID>` (or `--all`) or by restarting the instance.

**More options** contains:

| Option | Default | Key |
|---|---|---|
| Banner text | "DeepSeek Harness is using your computer" (dynamically branded per standalone harness, e.g. "Antigravity is using your computer") | `indicatorText` |
| Banner position | Top | `indicatorPosition` |
| Keep visible after an action | 800 ms (200–3000) | `indicatorIdleMs` |
| Show the stop key on the banner | On | `indicatorStopHint` |
| Visible in remote sessions and recordings | On | `remoteIndicatorVisible` |
| Overlay content | Source (or "AI summary"; AI summaries use additional model requests) | `progressOverlayMode` |
| Overlay opacity (%) | 60 (20–100; higher values make the overlay more opaque) | `progressOverlayOpacity` |
| Overlay position | Top right (any corner; becomes custom after dragging) | `progressOverlayPosition` |
| Lock overlay | On (click through the overlay when locked) | `progressOverlayLocked` |
| Overlay lock shortcut | Empty | `progressLockShortcut` |
| Ignore injected Esc | Off | `physicalEscOnly` |

With **Ignore injected Esc** (`physicalEscOnly`, added in `v0.7.2`, `#201`) enabled, Esc events marked as software-injected by Windows do not interrupt takeover; before remote desktop use, set and test an extra stop shortcut. While **Visible in remote sessions and recordings** is on, remote-control tools, screen sharing and recorders can capture the cues and the progress overlay, including the model's reasoning and replies shown in it. When off, the plugin asks Windows to exclude them on the capture paths that support it. Click **Preview** to see the cues on screen.

## Updates

| Option | Default | Key | Notes |
|---|---|---|---|
| Auto-check for updates | On | `updateCheck` | Automatically checks npm for the latest version when DSH starts. |
| Auto-update | Off | `autoUpdate` | Installs a new version found at startup; it takes effect after a restart. Not available under `dsh web`. |

When a newer release is available, a soft-blue **Update** button appears in the settings title bar to install in one click (`#199`), with an **Auto-update** prompt offered in the progress card and completion dialog, alongside a new-version badge in the plugin list summary. See [Installation and Updates](Installation-and-Updates#updating).

## Advanced

| Option | Default | Key | Notes |
|---|---|---|---|
| Trusted build folders | Empty (session-scoped) | — | Added in `v0.7.3` (`#240`/`#245`): in non-elevated DSH, lets you manually authorize up to 8 dedicated local build output folders (optionally including subfolders) so local Full Access chats in this DSH run can launch verified argument-free EXEs directly via `launch_app`. Revocable anytime; clears automatically on DSH exit, Restore defaults, disabling Desktop control, or switching to Virtual machine mode. |
| Local icon detection (experimental) | Off | `visualControlsEnabled` | Turn on when DSH sees a window but can't find its toolbar icons. Uses a local OmniParser model, see below. |
| Trigger | Auto fallback | `visualFallbackMode` | Auto fallback (`auto`): detects icons when the control tree is sparse or truncated. Explicit only (`explicit`): only when asked, avoiding automatic runs. |
| Python path | Empty | `visualPython` | When empty, finds the environment created by the setup guide. |
| Task notes | On request | `learningMode` | Off (`off`), On request (`explicit`; say "learn this" in chat), or Automatic (`auto`). |
| Review frequency | Weekly | `learningFrequency` | Daily, Weekly, or Every 20 tasks. Only changeable in Automatic mode; reviews run when new notes exist, using one model request per review. |
| View notes and workflows | — | — | Opens the two-tab window for workflows, site recipes, and task notes, see below. |
| Configure other AI clients | Standalone bottom card | — | Labeled `22 presets · Any MCP`; lists quick picks and all 22 presets, single-package commands, and read-only setup guidance (zero scanning/writes), see below. |

### View notes and workflows

Click **Settings → Computer Use → Advanced → View notes and workflows** to open the two-tab window (see [Workflows and Task Notes](Workflows-and-Learning)):

- **Workflows & recipes**: Manage saved v2 workflows (matched by **Keywords**), zero-plaintext drafts created via **Create workflow draft** (or `/wincu save-workflow`, with write steps highlighted for review before clicking **Save workflow**), import (Chrome DevTools Recorder JSON or portable DSH bundles), export, drift repinning (`workflow-repin`), parameterized **Send to chat to run**, and 7 built-in read-only local **site recipes** (including GitHub and arXiv, supporting preview, **Check setup** / **Check recipe**, `eject`, and `reset`).
- **Task notes**: Inspect, re-enable, or delete per-app/per-site task notes, review entries flagged after version drift or consecutive failures, and run **Review now** under Automatic mode.

### Use in other AI clients and standalone Web Settings UI

The standalone bottom multi-client card is titled **Configure other AI clients** (`22 presets · Any MCP`, with an alphabetical searchable client picker added in `v0.7.2`, `#230`):

- **Strictly dormant by default (zero scanning, zero network, zero external writes):** The single `dsh-computer-use-win@0.7.3` package ships `wcu-mcp`, `wcu-settings`, and `wcu-install` together, yet never loads setup scripts, never scans installed clients, makes zero network calls, and never edits external configs when installing, starting DeepSeek Harness or MCP, opening Settings, or expanding this card. Quick picks highlight **Antigravity**, **OpenClaw**, **Cursor**, **WorkBuddy**, **TRAE**, and **Qoder**, with all **22 presets** (15 snippet-only + 7 safe JSON auto-merge) searchable in A–Z order; any MCP client can also connect directly via `wcu-mcp`.
- **Read-only commands and copyable prompt:** The card displays the single-package install command (`npm install -g dsh-computer-use-win`), `wcu-install install <id> --dry-run` preview commands, and a copyable setup prompt for DSH. Adapters run only when you explicitly invoke `wcu-install` or `wcu-settings web --harness <id>`.
- **Standalone Web Settings UI and CLI**: For standalone harnesses, run `wcu-settings web --harness <id>` to launch a localhost (`127.0.0.1`) Web Settings UI (exact `Host` check, one-time `#pair=` exchanged for an in-memory `X-WCU-Token`, zero CORS, strict CSP, owner ACL gating, safe corrupt-config backup and recovery in `v0.7.2` `#228`, and idle auto-exit) with static **Environment check** (checks local Node.js version, desktop component files, settings, and extension connection files—distinct from DSH's live browser **Connection diagnostics**), shortcut recorder, and progress overlay controls (saves display **Local settings saved**). CLI subcommands (`wcu-settings get|set|reset|resume|doctor|check-update`, where `wcu-settings doctor` runs the static Environment check and `wcu-install doctor` checks standalone client MCP configs) are detailed in [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables).

### Local icon detection

- **Environment**: Python 3.11. The first detection downloads about 281 MB of models; describing unfamiliar icons downloads about 1.08 GB more. A CUDA-capable environment uses an NVIDIA GPU automatically; otherwise the CPU is used. In Virtual machine mode, prepare this inside the guest.
- **Easiest way**: expand **Set up and check icon recognition**, copy **Recommended: let DSH do it** at the top, and send it to DSH so it prepares the Python environment and packages for you.
- **Do it yourself**: on the Windows that runs the desktop backend, run

  ```powershell
  python -m pip install torch==2.7.0 torchvision==0.22.0 --index-url https://download.pytorch.org/whl/cpu
  python -m pip install "transformers==4.46.3" "huggingface-hub>=0.26,<1" pillow numpy timm einops safetensors
  ```

  then click **Check environment**. It lists the Python version, missing packages and the model source, and points to the step to fix.
- **If Hugging Face cannot be reached**: use the two commands under **If Hugging Face cannot be reached** on the settings page to prepare the models through hf-mirror.com into `%LOCALAPPDATA%\dsh-vision\models` (about 1.4 GB). Every file is checked against a pinned SHA-256 before loading, so a mirror cannot swap the models. Setting `HF_ENDPOINT` to a mirror globally is not recommended.
- **Offline use**: in the plugin folder on a connected machine, run `python scripts/visual-controls.py --prepare <model folder>`, copy the whole folder to the target machine, and point the `WCU_VISION_MODELS` environment variable at it.

The result is reported in `vision.status` of the tool result: `ready` means done; with `loading`, wait a moment and observe the same window again; with `unavailable`, check `reason`.

## Related pages

[Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Tools Reference](Tools-Reference) · [Workflows and Task Notes](Workflows-and-Learning) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables)
