[简体中文](常见问题) | **English**

For specific errors, see [Troubleshooting](Troubleshooting) and [Error Codes](Error-Codes). Illustrated guides are also available at [computeruse.win](https://computeruse.win/).

## Basics

### What does this plugin do?

**Computer Use Win** (`dsh-computer-use-win`, `v0.7.3`, 2026-12-26) lets DeepSeek Harness (DSH) and multiple other Windows AI clients (any MCP-compatible client can connect via `wcu-mcp`) read and operate your Windows desktop apps and web pages: inspect controls, click, type, switch windows, fill web forms, bridge verified files and snippets between desktop and browser, and confirm each step. It is open source under the MIT license and adapted from [cgissing/windows-computer-use](https://github.com/cgissing/windows-computer-use).

### How does CUWin Plugin work with DSH `0.3.0-rc.5`'s built-in Computer Use?

DSH `0.3.0-rc.3` through `0.3.0-rc.5` enable built-in Computer Use by default. Starting in `v0.7.0`, **CUWin Plugin** and **DSH Official** are **strictly mutually exclusive (choose one per chat)** and never run simultaneously:

- The neutral composer button beside the message box is shown by default; starting in `v0.7.1`, **New chat** defaults to **Last used** (initially on with **CUWin Plugin** `desktopEngine: "wincu"`, with a one-time upgrade migration from legacy `off` / follow-global settings). You can switch per chat at any time, or choose **Hide composer button…** in its menu to hide the entry across all chats without changing permissions or engine selection (restore anytime under **Settings → Computer Use → Main switches → Show control button in chat**).
- Selecting **CUWin Plugin** hides official `cua_run_code`/`cua` tools and strips the ~16.5 KB `computer-use:dsh-cua` system prompt section via `tools.guard` and `system-prompt/assemble` without editing official settings (uninstalling restores official CUA cleanly).
- Selecting **DSH Official** pauses and hides all Computer Use Win tools, prompts, task note recall, and plugin-only quick actions while remembering your previous control selection across reloads. If official CUA is disabled, it displays **Inactive** without silently falling back to Computer Use Win.

For a side-by-side comparison of technical focus, see [discussion #175](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/175) (Chinese).

### Why are Computer Use tools unavailable in DSH `0.3.0`'s Chat preset?

DSH `0.3.0`'s (`0.3.0-rc.3`–`0.3.0-rc.5`) built-in **Chat** preset allows web search only. Switch to a standard or agent mode to use Computer Use.

### Why does turning off both Desktop and Browser under CUWin Plugin show "No lane selected" and keep the menu open?

Under **CUWin Plugin**, Desktop and Browser can be toggled independently. The top-level **Computer Use** master toggle has four states: `On`, `No lane selected`, `Off`, and `Inactive`. Turning off both sub-switches sets the state to **`No lane selected`** and **keeps the menu open** so you can turn either lane back on right away, without switching engines or dismissing the popover.

### Can I use it outside DSH? Which Windows AI clients are supported?

Yes. `v0.7.3` ships **22 curated Windows AI client presets** (and works with any MCP client via `wcu-mcp`) from the single `dsh-computer-use-win` package—providing the local `stdio` MCP server (`wcu-mcp`), local Web Settings UI (**`wcu-settings web --harness <id>`**), and on-demand setup CLI (`wcu-install`, strictly dormant by default until explicitly run):

- **Snippet-only clients (`snippet_only`, 15)**: **Antigravity** (`antigravity`, also supporting `wcu-install plugin antigravity --prefer-external-browser on` to install the native plugin and prefer your external browser), `openclaw`, `workbuddy` (CodeBuddy), `trae`, `qoder`, `opencode`, `zcode`, `kimi-code`, `autoclaw`, `lobsterai`, `hermes`, `goose`, `kilocode`, `copilot`, and more; the overlay also recognizes QwenWork (`qwen-work`) and Doubao Work (`doubao-work`).
- **Auto-merge JSON clients (7)**: `cursor`, `vscode`, `gemini-cli`, `windsurf`, `cline`, and 2 additional JSON clients (run `wcu-install list` for the full ID table).

Standalone clients isolate settings and data per `WCU_HARNESS_ID` and auto-connect to the local Chrome/Edge/Firefox extension. See [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables).

### Which systems are supported?

Windows desktop only. When running `dsh web` inside WSL2, the plugin can invoke Windows `powershell.exe` over WSL interop for desktop actions; for browser tasks, use a native Linux browser inside WSL2 or mirrored networking with remote debugging (see [Troubleshooting](Troubleshooting#browser) and [Browser Use](Browser-Use)). macOS is not supported.

### Do I need to install Node.js separately?

Not for DSH Desktop, which ships its own runtime. You need Node.js 22 or newer:

- for standalone non-DSH Windows AI clients (Antigravity, Cursor, OpenClaw, etc.) running `wcu-mcp` / `wcu-settings`, on this PC;
- for `dsh web`, on this PC;
- for Hyper-V, VirtualBox, or remote Windows, inside the VM or on the target;
- for Windows Sandbox, on this PC (mapped read-only into the sandbox).

### Does the plugin cost anything?

The plugin is free and open source. Model usage costs depend on the model provider configured in DSH or your AI client.

## Using it

### Can I keep using my PC while it works?

Yes. The default **Low disruption** desktop mode completes most steps in the background through UI Automation and borrows the physical mouse/keyboard only when needed before returning focus and the pointer. Switch **Work mode and tools → Desktop mode** to **Foreground** when you step away, or adjust screen-sharing visibility and **Task notes** individually in Settings when needed. See [Work Modes and VMs](Work-Modes-and-VMs).

### How do I stop it?

- During keyboard/mouse takeover: press `Esc` (or your custom **Stop shortcut**) to stop foreground desktop actions, or park the physical cursor in the top-left corner for 500 ms (physical corner failsafe).
- During web or background actions: click DSH's **Stop task** button, click **Stop all actions in this browser** (compact: **Stop all actions**; labeled **Stop** in published `0.2.0` store builds) in the extension menu, or click **Cancel** on the browser debugging bar.
- In standalone clients (`#179`): clicking **Stop this instance** on the overlay or pressing `Pause` halts only that Computer Use Win instance (physical `Esc` stays global for foreground desktop actions); resume via `wcu-settings resume --harness <id> --pid <PID>` or restart that instance.

See [Stop at any time](Safety-and-Privacy#stop-at-any-time).

### Will login, QR codes, or CAPTCHAs hit a 90-second timeout?

No. Introduced in `v0.7.0`, **human handoff** (`HandoffStore`) detaches login, password, OTP, payment, and CAPTCHA waits from the 90-second tool timeout and turns on the **Privacy curtain** (pausing screenshots and DOM/UIA reads). After completing the step yourself, click **I'm done, continue** or send `/wincu resume`; Computer Use Win performs a read-only check (`resuming_verify`) to verify the result before continuing without re-submitting.

### What do `Ctrl+Shift+K` and `/wincu` slash commands do?

- **`Ctrl+Shift+K`**: opens the global quick command palette in DSH (IME-safe) to run **Connection diagnostics**, pause or resume handoff, export the latest Replay Report, or launch saved workflows.
- **`/wincu` local commands (zero model tokens)**: starting in `v0.7.0`, **6 local commands** stay registered even when you choose **Hide composer button…** or turn off **Settings → Computer Use → Main switches → Show control button in chat**: `/wincu status`, `/wincu doctor`, `/wincu pause`, `/wincu resume`, `/wincu workflows` (`wf`), and `/wincu save-workflow` (`save-wf`). When **Show control button in chat** is enabled, `/wincu on|off|toggle|desktop|browser|engine` also switch controls or engines directly in chat.

### Which apps can it operate? What about pure-bitmap VM or RDP/VNC windows?

The plugin prefers Windows UI Automation (UIA) and also provides structured Office/WPS COM outlines (`<= 350 ms`), Win11 multi-tab Notepad/File Explorer support, and WeChat 4.0 Qt support:

| App type | How well it works |
|---|---|
| Win32, WinForms, WPF | Clear controls; most reliable |
| UWP, WinUI (such as Calculator, Win11 Notepad) | Rich controls; targeting by window handle is reliable |
| Electron and Chromium-based apps | Page controls readable; deep trees compacted automatically |
| Pure-bitmap windows (VM consoles, RDP/VNC, canvases, PDFs, games) | Minimal UIA trees; pixel coordinate ruler grid **`grid: "coords"`** (`#165`, added in `v0.7.0`) works alongside WinRT OCR and optional local OmniParser |

Apps running as administrator and UAC prompts are out of reach. See the repository document [App Technology Matrix](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/app-technology-matrix.md).

### What is the difference between Browser Connector `0.1.2` and `0.2.0`? Which version is in the stores?

Current distribution status for **Computer Use Win Browser Connector** `0.2.0`:

- **Microsoft Edge Add-ons**: **`0.2.0` is live** for direct install or update.
- **Chrome Web Store & Edge Add-ons**: **`0.2.1`** is rolling out via store review while **`0.2.0` remains live and compatible with `v0.7.3`** (also works on Brave, `#197`/`#198`; offline Chromium ZIP is available at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`, and `v0.7.3`'s bundled developer-mode `browser-extension\` folder includes `0.2.1` with `#189` Activity history).
- **Firefox 142+ (`#186`, `#246`/`#247`, `#249`)**: MV3 add-on **`0.2.1`** (Gecko ID `computer-use-win@computeruse.win`) is **live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** and also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for persistent offline install (unsigned ZIP / `about:debugging` is for temporary debugging only; `v0.7.3` also detects official Firefox installed in non-default local drive folders automatically).

Compatibility and capabilities:

- **Backward compatibility**: `0.1.2` on Chrome/Edge continues to work for basic single-client control, but multi-client Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` and task-scoped tab borrowing (`browser_borrow` / `browser_return`) returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`.
- **Features requiring `0.2.0`**: **Strict single-tab / Balanced borrow / Trusted sites** 3-tier access modes + `#178` **Allow this site (session)** (in-memory same-origin grant up to 30 min, auto-detached on expiry or cross-origin nav, never granting close rights on user tabs), task-scoped borrowing of up to 20 open tabs (`read_only`/`read_write`, never closing user tabs), Class B 6-factor confirmations (warning on up to 5 pre-checked checkboxes in the same `<form>`), multi-client Named Pipe Broker (`v0.7.1` `#187`/`#188` also fixes same-user `EACCES` pipe denials between elevated primary servers and standard-privilege browser extension hosts), Win11 Smart App Control Node-host fallback, popup **Reconnect now**, and the `Ctrl+K` palette. Chrome/Edge `0.2.0` includes the 4-tab side panel (**Live Tasks / Demo recording / Library / Access & Diagnostics**; labeled **Recording** in published `0.2.0` store builds), optional `notifications`, `chrome.storage.session` restart reconciliation, Level-4 PageOps, and the debugging-bar Cancel connection lock; Firefox 142+ `0.2.0` provides a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**; no Demo recording), declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`), blocks restricted Mozilla pages, and reports `trustedClick: false`.

See [Browser Use](Browser-Use).

### Is Firefox supported?

**Yes, via two distinct paths:**

1. **Firefox 142+ Browser Connector `0.2.1` (`#186`, `#246`/`#247`, `#249`)**: the MV3 **Computer Use Win Browser Connector** add-on (Gecko ID `computer-use-win@computeruse.win`) connects directly to your visible, signed-in Firefox tabs (starting in `v0.7.3`, official Firefox installed in non-default folders such as `D:\Firefox` is detected automatically). Install `0.2.1` from [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) or install the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) offline for persistent use (unsigned ZIP / `about:debugging` is for temporary debugging only and resets on restart). It provides a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**; no Demo recording), declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`), blocks restricted Mozilla pages (`addons.mozilla.org`, `accounts.firefox.com`), and reports `trustedClick: false` for synthetic WebExtension events.
2. **Dedicated DSH browser (experimental headless WebDriver BiDi)**: separate from the Firefox extension above, this background-only lane runs headless with no per-site sign-in allowlist isolation. If a site requires native `isTrusted` clicks or demo recording, use Chrome/Edge or the dedicated lane.

### Are portable or non-standard Chromium browsers like Chrome++ supported?

Yes (`#159`, `#186`, `#195`/`#196`). Enter the custom `.exe` path (Chrome++, portable Chromium, or custom `firefox.exe`) under **Settings → Computer Use → Web and browser** or click **Register browser** in **Connection diagnostics** (or **Service status → Show details**) so Computer Use Win registers the Native Messaging Host and supports both extension connectivity and browser launch.

### Are multiple monitors and high DPI supported?

Yes. Coordinates are always physical pixels of the target desktop; monitors to the left of or above the primary monitor can have negative coordinates, and per-monitor DPI scaling is converted individually.

### Can it work in a VM? What about Windows Home?

Yes. Pro, Enterprise, and Education can use Hyper-V or Windows Sandbox; Home can use local VirtualBox (7.2+) or remote Windows (WinRM, experimental). See [Work Modes and VMs](Work-Modes-and-VMs#virtual-machine).

### Can I save common procedures and reuse them?

Yes. Click **Create workflow draft** on a completed turn summary (or send `/wincu save-workflow`) to generate a `v2` workflow draft without plaintext inputs (auto-linking `$artifact:` tokens and parameter slots), then review and click **Save workflow**. Replay limits controlled self-healing to read-only navigation steps (capped at 3 heals/run) while write and risky steps halt on page drift. Built-in read-only site recipes are also included; see [Workflows and Learning](Workflows-and-Learning).

## Performance and cost

### Do the tools take up a lot of context?

You can pick a tool loading preset. Exact `v0.7.3` measurements from `docs/tool-context-sizes.json`:

| Preset | Tools | `tools/list` (UTF-16 chars) | `instructions` (UTF-16 chars) |
|---|---:|---:|---:|
| `full` (**All**, default) | 26 | 43,287 | 1,988 |
| `lite` (**Essentials**) | 12 | 24,253 | 1,988 |
| `lazy` (**On demand**) | 1 | 1,785 | 2,186 |
| `browserOnly` (**Browser control** only) | 23 | 31,944 | 1,339 |
| `desktopOnly` (**Desktop control** only) | 26 | 38,651 | 1,155 |

In addition, selecting **CUWin Plugin** on DSH `0.3.0-rc.3`–`0.3.0-rc.5` strips the ~16.5 KB official CUA prompt so the two prompts never stack, and runtime compaction (static-chrome outline folding, `@repeat(N)` sibling folding, `observeAfter` inline deltas, and `batch.collectObservations` under a `<10 KiB` whole-response budget) keeps per-turn payloads small. See [Tools Reference](Tools-Reference#loading-presets-and-context-budget).

### Will screenshots flood the chat?

No. Screenshots return as local PNG file paths rather than raw image bytes in text. Computer Use Win uses lossless PNG Sub filtering, exact frame-hash deduplication (`skipIfUnchanged`), and host-side compaction of older temporary screenshots.

## Privacy and safety

### Where does my screen content go?

UI reading, OCR, icon detection, screenshots, and input all run on the Windows desktop you chose, and results go to your client. Whether they are sent to a remote model depends on your client and model setup. See [Safety and Privacy](Safety-and-Privacy#data-and-privacy).

### Could it pay for or delete something on its own?

Even under DSH's **Full Access** preset, `v0.7.3` enforces Class A password/OTP/payment human blind takeover, desktop high-risk `hardGate` (such as `Shift+Delete`, destructive terminal commands, and admin/script hosts), CaMeL cross-origin taint and secret-egress blocking, and Computer Use Win Browser Connector `0.2.0+` site approvals and Class B 6-factor confirmations. Because automated checks still cannot infer the business meaning of every ordinary web button, state "confirm with me first" in your prompt for sends, payments, or deletions, and run risky work in a sandbox or VM. See [Two layers of confirmation](Safety-and-Privacy#two-layers-of-confirmation).

### Are passwords recorded?

Not deliberately. Browser and desktop password/OTP fields are blocked pre-dispatch by Class A takeover; structured browser reads return length only for password, OTP, and card fields; workflows, task notes, summaries, and diagnostics exclude typed plaintext, and shared summaries redact Windows account SIDs to `<sid>`.

## Other

### Is PowerShell 7 supported?

The desktop backend runs on the built-in Windows PowerShell 5.1 by default, where WinRT OCR is tested end-to-end. The CI matrix (10 DSH versions plus 16 parallel desktop shards across `powershell.exe` and `pwsh.exe`, 26 jobs total) tests both shells, though OCR under PowerShell 7 is currently covered by protocol tests only.

### How do I suggest something or report a problem?

- Feature ideas: [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas)
- Questions: [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a)
- Bug reports: read [Reporting Issues](Reporting-Issues) first, then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new)
