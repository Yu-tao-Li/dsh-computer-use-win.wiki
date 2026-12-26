[简体中文](故障排查) | **English**

Find fixes by symptom. For exact error code definitions, see [Error Codes](Error-Codes); for general questions, see the [FAQ](FAQ).

## Start with Connection diagnostics

When something fails to connect or run, use the diagnostic entry point that matches your environment:

- **DSH Settings top bar — Service status → Show details**: open **Settings → Computer Use**, click **Show details** on the top **Service status** bar to view live status, or click **Refresh** to update it.
- **DSH `/wincu doctor` (Connection diagnostics)**: run `/wincu doctor` in chat (zero model tokens) or press `Ctrl+Shift+K` → **Connection diagnostics** (**Recheck**).
- **Standalone Environment check (`wcu-settings doctor` / `wcu-settings web`)**: for standalone AI clients (Antigravity, Cursor, OpenClaw, etc.), run `wcu-settings doctor` in PowerShell or open the local Web Settings UI via `wcu-settings web --harness <id>` and view **Environment check** (**Recheck**). This checks static local prerequisites — Node.js version, desktop helper files, client settings state, and extension connection files — **distinct from live browser connection diagnostics** (CLI `wcu-settings doctor` also reports named-pipe elevation status).
- **Client setup check (`wcu-install doctor`)**: run `wcu-install doctor` in PowerShell to verify standalone AI client MCP configs and manifest state.

**Connection diagnostics** (and **Service status → Show details** in DSH) runs **4 checks** with deterministic L1–L4 upstream guidance, static allowlisted **Copy prompt for DSH** buttons (`#224`), per-layer fix actions (including confirmed CUWin-only **Reset folder permissions**, `#222`), and one-click **Copy troubleshooting summary**:

| Check | What it verifies | Available fix actions |
|---|---|---|
| **1. Desktop service & permissions** | Desktop backend health, control folder, `#180` private NTFS ACLs, and UIPI boundaries | Restart desktop service, Restore control dir, Copy prompt for DSH |
| **2. Local extension connection** | Native Messaging Host registration (including Brave `#197`/`#198`), named-pipe listener, boolean elevation status, Step 2 NTFS ACL denial details (`#220`), and privilege match | Repair local connection config, Reset folder permissions (with confirmation), Copy prompt for DSH |
| **3. Browser extension connection** | Edge / Chrome / Brave / Firefox extension enabled state, `0.1.2` vs `0.2.0` / `0.2.1` version, custom/non-default browser path (including Chrome++ `#195`/`#196` and non-default official `firefox.exe` `#246`/`#247`), and connection lock state | Register browser, View install instructions, Open extension store (View update instructions), Copy prompt for DSH |
| **4. Tab status** | Active browser connection liveness and detected or authorized tab status | Clear stale browser connections, Recheck tab status, Copy prompt for DSH |

If the issue persists:

1. **Fully quit and reopen DSH**: right-click the tray icon → **Quit**, then reopen DSH Desktop (closing the window alone keeps the old plugin process running).
2. **Copy a redacted summary**: click **Copy troubleshooting summary** in **Connection diagnostics**, **Service status → Show details**, or on a turn summary (Windows account SIDs are redacted to `<sid>` automatically).
3. **Export full diagnostics**: click **Report a problem** at the top right of Settings to export a diagnostics TXT; see [Reporting Issues](Reporting-Issues).

## Installing and updating

| Symptom | Cause and fix |
|---|---|
| The new version does not appear after installing or updating | DSH is usually still running the old version in the tray. Right-click the tray icon → **Quit**, reopen, and confirm you installed into the active profile (`desktop` for DSH Desktop), see [Installation and Updates](Installation-and-Updates#check-the-installed-version). For standalone clients, run `npm install -g dsh-computer-use-win@latest` and restart the client |
| **Update** in Settings keeps waiting for the plugin market | `0.6.4` and earlier wait for the plugin market listing (24 hours after release). Run the install command in DSH Terminal instead, see [Installation and Updates](Installation-and-Updates#064-and-earlier); in `v0.7.2`, clicking the soft-blue **Update** button in the title bar installs in one click (`#199`), with **Auto-update** offered in the progress card and completion dialog |
| Update fails with folder in use (`UPDATE_LOCKED`) | Quit and reopen DSH, close File Explorer windows open on the plugin folder, and retry |
| Checking for updates fails (`NPM_CHECK_FAILED`) | Check network access and retry, or [update from the terminal](Installation-and-Updates#update-from-the-terminal-and-in-place-standalone-upgrades) |
| **Auto-update** is greyed out | `dsh web` started from a CLI has no host package manager; update from the terminal |
| Update interrupted and old version could not be fully restored | Keep the backup path shown in Settings and [report it](Reporting-Issues) |

## Agent can't see tools or engine conflict

Check in order:

1. **DSH `0.3.0-rc.3`–`0.3.0-rc.5` Chat preset**: the built-in **Chat** preset allows web search only. Switch to a standard or agent mode for Computer Use.
2. **Engine choice and composer button**: click the composer menu beside the input box and confirm **CUWin Plugin** is selected (mutually exclusive with **DSH Official**):
   - If both **Desktop control** and **Browser control** sub-switches are turned off under **CUWin Plugin**, the top-level toggle displays **`No control enabled`** / **`No lane selected`** and keeps the menu open so you can re-enable either control directly.
   - If **DSH Official** is selected while official built-in Computer Use is disabled, the toggle displays **`Inactive`** without falling back to Computer Use Win.
   - If you chose **Hide composer button…** in the menu or turned off **Show control button in chat**, the button stays hidden across all chats without changing permissions or engine selection—restore it under **Settings → Computer Use → Main switches → Show control button in chat**. If **New chat** is set to **Always off** (default since `v0.7.1` is **Last used**), click the composer button or send `/wincu desktop on` / `/wincu browser on`.
3. **Cross-engine overlap (`WCU_ENGINE_BUSY`)**: returned when a cross-engine tool call overlaps an **in-flight tool call from the previous engine in the same chat session**. It does **not** lock the entire turn or prevent clicking the UI switch—wait for the running call to finish and retry.
4. **Main switches & tool loading**: globally disabled controls cannot be enabled in chat; **On demand** (`lazy`) starts with 1 management tool and loads others on demand (expected); under **Custom**, verify the needed tools are ticked.
5. **Plugin not loaded**: fully quit and reopen DSH from the tray.

If tools are still missing, inspect **Host MCP registration** in the diagnostics TXT:

| Field | Meaning |
|---|---|
| `configuredToolCount` | Number of tools allowed by settings |
| `registeredToolCount` | Number of tools in DSH's global registry |
| `liveAdapterCount` | Number of plugin instances in the same DSH process |
| `firstBridgeStartupMs` | Initial wait time for bridge startup and tool registration |
| `peerMismatches` | Version mismatches between the plugin and DSH's bundled bridge package |

If DSH registered the tools but the agent still cannot see them, a custom preset or agent scope may be filtering global tools—please [report it](Reporting-Issues) with the diagnostics TXT.

## Private NTFS ACL errors (`[WCU-ACL]` / `storage_untrusted`, `#180`)

Symptom: **Connection diagnostics** Layer 1 (**Desktop service & permissions**) reports `storage_untrusted`, or logs show `[WCU-ACL]` stating that the plugin data directory is not a private NTFS folder.

Cause: both Node and PowerShell verify that the plugin data directory (`%USERPROFILE%\.dsh\dsh-computer-use-win` or `WCU_DATA_DIR`) has private NTFS permissions without broad grants (`Everyone`, `BUILTIN\Users`, or unexpected ACEs) and without UNC/device/ADS/reparse-point escapes.

How to troubleshoot safely:

1. **Read the read-only hints & optional confirmed reset (`v0.7.2`, `#208`, `#219`, `#222`, `#225`)**: **Connection diagnostics** (or **Service status → Show details**) and host logs report the offending ACE source (`inherited` vs `explicit`), rights, and SID markers such as `S-1-1-0 (Everyone)`, `S-1-5-32-545 (BUILTIN\Users)`, or **`[unresolved SID]`**. Diagnostics **never silently modify your NTFS ACLs**. In `v0.7.2`, you can use **Copy prompt for DSH** for read-only guided checks or explicitly confirm **Reset folder permissions** to tighten **only** the CUWin data folder itself to your user account, `SYSTEM`, and Administrators (never touching parent `AppData` or profile folders) and retry native-host registration.
2. **Inspect ACLs read-only in PowerShell or cmd** (avoid Git Bash / MSYS, which can rewrite Windows paths and `/` flags):

   ```powershell
   icacls "<your-plugin-data-folder>"
   ```

3. **Verify scope before any manual edit**:
   - An `[unresolved SID]` can be an unreachable domain account rather than a deleted account.
   - Changing a parent directory affects all sibling folders.
   - `icacls /remove:g` removes every grant for that SID; never run `/inheritance:r`, `/T`, or `/reset` blindly.
   - If you confirm an explicit `Allow` ACE belongs to a deleted account and decide to remove it manually, back up the ACL first, match the exact explicit `Allow`, SID, rights mask, and inheritance/propagation flags uniquely with `.NET` `FileSystemSecurity.RemoveAccessRuleSpecific` (using `AccessControlSections::Access`), stop on any ambiguity, verify all other `Allow`/`Deny` rules remain intact, and restart your client.
4. **Privacy redaction**: **Copy troubleshooting summary** and shared diagnostics automatically redact `S-1-5-21-*` and `S-1-12-1-*` SIDs to `<sid>`.

## The desktop backend won't start

Symptom: every desktop tool fails with `Backend process exited` or `WCU_BACKEND_STARTUP_FAILED stage=…`.

- The desktop backend uses the built-in Windows PowerShell 5.1 (`%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`). Confirm it exists and is not blocked by application control policy.
- After `stage=` is the failing stage, and after the colon is the reason; include that line and the diagnostics TXT in your issue.
- The desktop backend runs only on Windows or via WSL2 interop; other platforms return `WCU_PLATFORM_UNSUPPORTED`.

### Standalone instance is stopped (`#179`)

In standalone clients (Antigravity, Cursor, OpenClaw, etc.), clicking **Stop this instance** on the overlay or pressing `Pause` halts only that Computer Use Win instance until explicitly resumed. Run:

```powershell
wcu-settings resume --harness <id> --pid <PID>
```

(Or run `wcu-settings resume --harness <id> --all`, or restart that client / MCP server.)

## Clicks, typing, or blocked actions

| Symptom | Cause and fix |
|---|---|
| Click refused (`POINT_COVERED`) | Another window or overlay covers the target; close or move it and retry |
| Target window elevated (`ELEVATED_TARGET_DENIED`) or UAC/lock screen (`WCU_SECURE_DESKTOP_BLOCKED`) | Windows UIPI or secure desktop blocks standard-privilege input; complete this step manually or reopen the target app without elevation |
| Password/OTP/payment blocked (`DESKTOP_PASSWORD_FIELD_BLOCKED` / `HIGH_RISK_CLASS_A` / `WCU_PRIVACY_CURTAIN_ACTIVE`) | Class A protection and Privacy Curtain are active; finish manually then click **I'm done, continue** or send `/wincu resume` |
| Modal or native OS file dialog blocking (`WCU_TARGET_MODAL_BLOCKED` / `BROWSER_OS_DIALOG_OPEN`) | Handle or close the foreground modal/file dialog first, then continue |
| Loop or ping-pong halted (`*_LOOP_CIRCUIT_BREAKER`) | Repeated no-progress steps auto-paused; inspect the page or window state and continue |
| Chromium, Electron, or WinUI app ignores background messages | Switch to UIA controls or **Foreground** mode |
| Pure-bitmap window (VM console, RDP/VNC, canvas, PDF) has no controls | Use the screenshot pixel coordinate ruler grid **`grid: "coords"`** (`#165`), WinRT OCR, or turn on [Local icon detection](Settings-Guide#local-icon-detection) |
| Typed text incomplete (`INPUT_TEXT_INCOMPLETE`) | Inspect the field before retrying so text is not duplicated |
| Hidden-desktop app refuses clicks (`WCU_BACKGROUND_DESKTOP_LIMIT`) | Hidden desktop accepts UIA element actions only; launch with `desktop:"current"` for physical clicks, see [Work Modes and VMs](Work-Modes-and-VMs#hidden-desktop) |
| Another chat is busy (`COMPUTER_USE_BUSY`) | Only one chat uses the desktop at a time, and same-tab browser writes cannot overlap; wait or stop the other task |

## Browser

### Extension stuck on "Waiting for connection" (or "Waiting for DSH") / `Win32 Error 5` / `ERROR_ACCESS_DENIED`

1. **Check version and elevation status (`Win32 Error 5` / `EACCES` / `PIPE_ACCESS_DENIED`)**:
   - In `v0.7.0` and earlier, running the primary server **as Administrator** while Chrome, Edge, or Firefox launched its extension host under a standard Medium-IL split-admin token caused Windows to reject the named-pipe connection.
   - Starting in **`v0.7.1`** (`#187`, `#188`), elevated primary servers append only the minimal current-user client read/write ACE (`0x0012019B`, excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, `WRITE_OWNER`, and never granting `Everyone` or `Anonymous` write access; standard non-elevated servers short-circuit), fixing same-user elevated-server connections to standard-privilege browser extension hosts.
   - If `PIPE_ACCESS_DENIED` still occurs on `v0.7.1+`, inspect **Service status → Show details → Local extension connection** (or Layer 2 of `/wincu doctor` / `wcu-settings doctor`) for boolean elevation status and redacted privilege-mismatch guidance (never exposing account names/SIDs and never silently modifying NTFS directory ACLs). Fully quit any elevated or cross-account processes, then restart the browser and client under the same standard user account—**never loosen named-pipe ACLs to `Everyone` or run the browser elevated**.
2. **Reconnect and repair connection config**: click **Reconnect now** in the **Computer Use Win Browser Connector** popup (`0.2.0`), verify **Allow AI clients to control this browser** (labeled **Let DSH control this browser** in published `0.2.0` store builds) is on, and run **Service status → Show details → Local extension connection** repair.
3. **Pipe in use (`EADDRINUSE`)**: exit any stale DSH or host process and retry.
4. **If `ERROR_ACCESS_DENIED` persists with matching privilege levels (`#154`)**: while the popup shows "Waiting for connection" (or "Waiting for DSH"), click **Copy troubleshooting summary** in **Connection diagnostics** or export a diagnostics TXT via **Report a problem**, and post only `listener.state`, `stage`, `reason`, `errorCode`, and `lastHandshakeError` in [#154](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/154) (never post pipe names or keys). Use the **Dedicated DSH browser** meanwhile.

### Connection locked (`canceledLock`)

With **Computer Use Win Browser Connector `0.2.0`** on Chrome or Edge, clicking **Cancel** on the browser's native debugging bar activates a connection lock that refuses automatic re-attachment.

**Fix**: open the extension toolbar menu and click **Unlock connection** (labeled **Unlock and reconnect** in published `0.2.0` store builds).

### `EXTENSION_UPGRADE_REQUIRED` or `BROWSER_EXTENSION_UPGRADE_REQUIRED`

- **Cause**: **[Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/)** serves **`0.2.1`**, and **Microsoft Edge Add-ons** and **Chrome Web Store** serve **`0.2.0`** while rolling out **`0.2.1`**. An older `0.1.2` install on Chrome/Edge still works for basic single-client tasks, but multi-client Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` and task-scoped tab borrowing (`browser_borrow` / `browser_return`) returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`.
- **Fix**: Edge and Chrome (including Brave) users can update directly from Edge Add-ons or Chrome Web Store (`0.2.0` works with `v0.7.3` and updates automatically to `0.2.1` after store review; or load the bundled `browser-extension\` folder in developer mode if store access is unavailable); Firefox 142+ users can install **`0.2.1`** directly from [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) or install the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) offline (`#186`, Gecko ID `computer-use-win@computeruse.win`; unsigned ZIP / `about:debugging` is for temporary debugging only).

### Windows 11 Smart App Control blocking the native host

On Windows 11 systems with Smart App Control enabled, OS policy may block the locally compiled `.NET` `browser-host` executable. Computer Use Win **automatically falls back to the Node-host (`host.mjs`)** bridge so you do not need to disable Smart App Control. If Layer 2 (**Local extension connection**) still flags an error, run the local connection repair action and confirm the DSH runtime (or Node.js 22+ in standalone mode) is intact.

### Portable or non-standard browsers including Chrome++, Brave, and non-default Firefox (`#159`, `#195`/`#196`, `#197`/`#198`, `#246`/`#247`)

Starting in `v0.7.3`, official Mozilla Firefox installed in a non-default local drive folder (such as `D:\Firefox`) is detected automatically via read-only 64/32-bit registry lookup (`#246`/`#247`). For Chrome++ (including `version-<arch>.dll` setdll builds detected in `v0.7.2`), Brave (native host automatically registered under Chrome's HKCU key in `v0.7.2`), Chromium in a custom directory, or a portable `firefox.exe` (`#186`), enter the `.exe` path under **Settings → Computer Use → Web and browser** or click **Register browser** under **Connection diagnostics** Layer 3 (**Browser extension connection**) so Native Messaging Host registration and browser launch both recognize it.

### WSL2 browser connection (NAT vs Mirrored diagnostics card)

Windows Named Pipes cannot cross the WSL2 VM boundary, so the Windows Chrome/Edge/Firefox extension cannot attach directly from WSL2. Open the **WSL2 diagnostics** card in **Connection diagnostics** to verify your networking mode (`NAT` vs `Mirrored`) and `WSLg` status:

- **Option A (recommended — native Linux browser)**: install Linux Chrome, Chromium, or Edge inside WSL2 as the dedicated browser. Confirm `WSLg` is ready for visible windows, or turn off **Show dedicated browser window** to run headless.
- **Option B (connect to host Windows browser)**: add the following to Windows `%USERPROFILE%\.wslconfig`:

  ```ini
  [wsl2]
  networkingMode=mirrored
  ```

  Run `wsl --shutdown` in Windows PowerShell, reopen WSL2, and enable **Remote debugging** under **Can't install the extension? See alternatives** in Settings.

### Other browser issues

- **Extension off in Edge**: Edge may turn off unpacked extensions on startup; click **Turn on** in Settings to re-enable it.
- **The local browser extension is unavailable in virtual machine mode**: expected behavior—VM modes do not connect the host browser extension.
- **Firefox 142+ add-on `0.2.1` (`#186`, `#249`) restricted pages and synthetic clicks**: the Firefox MV3 add-on (Gecko ID `computer-use-win@computeruse.win`, live on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/) and available as a signed `.xpi`; unsigned ZIP / `about:debugging` is for temporary debugging only) blocks restricted Mozilla pages (`addons.mozilla.org`, `accounts.firefox.com`, returning `RESTRICTED_PAGE`), uses a 3-tab sidebar (no Demo recording), and reports `trustedClick: false` for synthetic WebExtension events. If a site rejects non-`isTrusted` clicks, use Chrome/Edge or the **Dedicated DSH browser**.
- **Dedicated DSH browser won't start**: choose **Custom**, enter the path, and click **Check**; for `BROWSER_PROCESS_EXITED`, open a new tab (kept sign-ins are preserved); see [Browser Use](Browser-Use#firefox-family-experimental) for the dedicated browser's experimental headless Firefox WebDriver BiDi mode (distinct from the Firefox 142+ Browser Connector add-on).
- **Remote debugging prompts "Allow" every time**: browser security design that the plugin cannot bypass; prefer Browser Connector.

## Virtual machines

- Each VM backend (Hyper-V, Windows Sandbox, VirtualBox 7.2+, Remote WinRM) provides **Configure connection** or **Check readiness** in Settings.
- For `WCU_HYPERV_DESKTOP_LOCKED`, unlock the guest VM desktop in Hyper-V Manager and retry.
- See [Error Codes](Error-Codes#virtual-machines) and [Work Modes and VMs](Work-Modes-and-VMs#virtual-machine).

## OCR and screenshots

- OCR uses built-in Windows WinRT OCR in memory (Raw BGRA) and is tested end-to-end under the default Windows PowerShell 5.1.
- Screenshots return local PNG paths and may carry `occludedPossible` when the window is covered. Starting in `v0.7.3` (`#235`/`#237`), confirmed Windows HDR monitors are captured on demand via DXGI FP16 tone mapping to standard sRGB (multi-monitor captures replace only HDR regions); if display topology changes mid-capture, retry after `WCU_DISPLAY_TOPOLOGY_CHANGED`.

## Still stuck

See [Reporting Issues](Reporting-Issues) to share a redacted **Copy troubleshooting summary**, diagnostics TXT (**Report a problem**), or **Export Replay Report** HTML alongside your plugin version, client/DSH version, and reproduction steps.
