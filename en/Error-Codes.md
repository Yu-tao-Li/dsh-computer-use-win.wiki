[简体中文](错误码速查) | **English**

When a tool fails, its result starts with an upper-case error code, for example `COMPUTER_USE_BUSY: …`. The agent handles most errors itself (observing again, trying another way, or asking you for help), and you can also see them in the step details of the chat, exported replay reports, and diagnostic summaries. Press Ctrl+F and search for the code.

This page lists common error codes for `v0.7.3` by category. For codes not listed here, see the repository document [MCP tools](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/mcp-tools.md), or [report a problem](Reporting-Issues).

## Stopping, engine switching, and concurrency

| Code | Meaning | What to do |
|---|---|---|
| `COMPUTER_USE_STOPPED_BY_USER` | You pressed Esc, the stop key, Stop in the extension, or **Stop this instance** / `Pause` on the standalone overlay; remaining actions are not run | In DSH, it resumes on the next task or when you say "continue". In standalone mode, per-instance stop halts only that process: run `wcu-settings resume --harness <id> --pid <PID>` (or `--all`) or restart that MCP server (physical `Esc` stays global) |
| `USER_STOPPED` | You clicked Stop or Cancel in Chrome, Edge, or Firefox through the extension, aborting browser control | The agent must not retry until you explicitly ask again |
| `USER_CANCELED_LOCKED` | Browser control was stopped, or **Cancel** was clicked on Chrome/Edge's debugging bar in Computer Use Win Browser Connector `0.2.0`, placing the extension in the **Connection locked** state (`dsh.sess.canceledLock`) | Open the extension popup or side panel and click **Unlock connection** |
| `COMPUTER_USE_CANCELLED` | DSH cancelled this call before it finished | Usually nothing to do |
| `WCU_ENGINE_BUSY` | On DSH `0.3.0-rc.3`–`0.3.0-rc.5`, an overlapping tool call from the other control engine (**CUWin Plugin** vs **DSH Official**) arrived in the same chat session while a call from the previous engine was still running | Wait for the in-flight call to finish and retry; this does not lock the UI toggle or the whole turn |
| `COMPUTER_USE_BUSY` | Another conversation is holding the desktop lock, a batch is still running, or two conversations hit a same-tab browser conflict | Wait for it to finish, or stop it first; passive `wait` wakes early when the desktop lock releases (different-tab browser calls interleave, with a 15 s cross-conversation in-flight wait queue) |
| `COMPUTER_USE_INPUT_UNAVAILABLE` | Windows refused the mouse or keyboard input, and the action was not replayed | Make sure the desktop is not locked and not on a secure desktop such as UAC, then observe again and retry |
| `COMPUTER_USE_PREVIOUS_INPUT_INTERRUPTED` | The previous input process exited unexpectedly | Observe the desktop again before acting; do not replay earlier input |
| `WCU_DESKTOP_SWITCHING` | The desktop mode or target desktop route is currently switching | Wait for the chosen desktop to connect before retrying |

## Settings, arguments, and lane state

| Code | Meaning | What to do |
|---|---|---|
| `TOOL_DISABLED_IN_SETTINGS` | This tool is turned off under **Tool loading** | Tick it again in Settings; the agent cannot turn it on for you |
| `INVALID_ARGUMENTS` | The arguments don't match the tool definition | Usually corrected by the agent. Also appears when `vision: true` is passed without **Local icon detection** turned on |
| `WCU_COMPUTER_USE_DISABLED` | **Desktop control** (or both desktop and browser) is turned off in Settings | Turn the switch back on in Settings |
| `WCU_BROWSER_DISABLED` | The **Browser control** main switch is off | Turn it on in Settings, or use `/wincu browser on` in the chat |
| `WCU_DISABLED_IN_SESSION` | Desktop and/or browser control is turned off for this conversation via the composer button, **New chat: Always off**, or `/wincu` | Turn **Computer Use** back on in the composer button (if hidden via **Hide composer button…**, restore it under **Settings → Computer Use → Main switches → Show control button in chat**), or run `/wincu on` |
| `INVALID_HARNESS_ID`, `INVALID_WCU_DATA_DIR` | Standalone `WCU_HARNESS_ID` or `WCU_DATA_DIR` failed strict local-path validation (e.g. invalid characters, UNC/device path, ADS, symlink/junction, or bare drive root) | Use a harness ID matching `^[a-z][a-z0-9-]{0,31}$` or an absolute local private NTFS path, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |

## Safety, Privacy curtain, and taint approvals

| Code | Meaning | What to do |
|---|---|---|
| `WCU_POLICY_DENIED` | A safety policy refused the action, for example a disallowed address, file or tab | Try another way; standalone MCP users can configure allowed folders, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |
| `WCU_APPROVAL_REQUIRED` | This step needs your approval in DSH, which it did not get | Approve the request in DSH and try again |
| `WCU_APPROVAL_STATE_UNAVAILABLE` | The approval state is temporarily unavailable; nothing was run | Try again later |
| `WCU_TAINT_ESCALATION_APPROVAL` | CaMeL cross-origin/multi-hop taint gate: untrusted external content (non-user-declared origin, cross-origin iframe, downloaded Zone 3/4 artifact, or untrusted desktop/OCR read) led to a cross-boundary write, egress, or sensitive action | Review the intended action and approve explicitly before retrying |
| `WCU_CONFIDENTIAL_PUBLIC_SINK_APPROVAL` | Confidential or sensitive session data is about to cross into a public web sink | Review the destination and payload, then approve only if intended |
| `WCU_MEMORY_WRITE_APPROVAL` | Persisting task notes (`experience.save`) or a workflow (`testCase.save`) from a tainted, error-prone, or unconfirmed turn requires explicit approval | Inspect the task note or workflow content to ensure no injected instructions, then approve |
| `WCU_SCOPE_ENVELOPE_VIOLATION` | An action or delayed redirect crossed outside the batch's declared `scopeEnvelope`, blocked pre-dispatch or during trailing `wait` re-check | Check whether the redirect was expected, adjust scope, or re-observe before continuing |
| `WCU_PRIVACY_CURTAIN_ACTIVE`, `PRIVACY_CURTAIN_ACTIVE` | **Privacy curtain** is active (page reading and screenshots are paused for sensitive human input); automation is paused | Finish your sensitive input and resume control before continuing |
| `HIGH_RISK_CLASS_A`, `DESKTOP_PASSWORD_FIELD_BLOCKED` | Target is a Class A sensitive field (password, OTP, payment, QR/SSO iframe, SMS verification trigger) or desktop password control; blocked pre-dispatch | Enter the credential or complete this step directly yourself |
| `BROWSER_DECEPTIVE_DESTINATION` | Visible link text displays a different domain than the actual destination URL | Verify the real destination URL or handle it directly before continuing |
| `BROWSER_CLICKJACKING_SUSPECTED` | Suspected clickjacking or transparent overlay above the target control | Inspect the page or handle the step yourself instead of forcing a click |
| `CLIPBOARD_PASTEJACKING` | Blocked suspected clipboard pastejacking into a terminal or sensitive desktop target | Review the clipboard or command text manually before pasting or running anything |
| `SECRET_EGRESS`, `LOCAL_CONFIDENTIAL_EGRESS` | Unconditional secret-egress or local-confidential-egress check blocked sending detected credentials or confidential tokens outward | Inspect and remove any secrets or confidential values from the payload before retrying |
| `WCU_DATA_ROOT_ACL_FAILED` (`[WCU-ACL]` / `storage_untrusted`) | The plugin or extension data directory failed the private NTFS ownership/ACL check, or uses a symlink/junction (`ReparsePoint`) | Move the data folder to a private NTFS folder owned by your account. If **Connection diagnostics** (or **Environment check** in standalone mode) reports `[unresolved SID]` (such as a deleted account or offline domain account), verify the principal with `icacls` in PowerShell/cmd before any manual ACL change (the plugin never auto-modifies ACLs) |

## Desktop input

| Code | Meaning | What to do |
|---|---|---|
| `POINT_COVERED` | Another program's window covers the click point; no click was made | Move the covering window, or use an element action |
| `ELEMENT_POINT_COVERED` | The click point belongs to another control; no click was made | Observe again, then act |
| `ELEVATED_TARGET_DENIED`, `WCU_ELEVATED_WINDOW_UIPI` | The target window runs with higher privileges (such as Administrator under UIPI); no input was sent | The plugin does not operate elevated windows; complete this step yourself |
| `WCU_SECURE_DESKTOP_BLOCKED` | Windows lock screen or UAC secure desktop is active | Unlock the screen or respond to UAC yourself before continuing |
| `INPUT_TARGET_ACCESS_UNCONFIRMED` | Windows does not allow confirming the target process's identity or privileges | Same as above; complete this step yourself |
| `INPUT_TARGET_UNAVAILABLE` | The target process cannot be found | Observe again and make sure the window still exists |
| `HOST_INPUT_DENIED` | The target is DSH itself or one of the plugin's helper windows | The plugin does not operate DSH itself |
| `WCU_TARGET_MODAL_BLOCKED` | A modal dialog is blocking the target window | Handle or close the modal dialog first |
| `WCU_TARGET_UNRESPONSIVE` | The target desktop window is not responding (hung); no input was sent | Check `list_windows` for a Ghost overlay or restart the application |
| `WCU_WINDOW_ON_OTHER_VIRTUAL_DESKTOP` | The target window is on another Windows virtual desktop | Switch to that virtual desktop or move the window to the current one |
| `WCU_TARGET_DRIFTED_BEFORE_COMMIT`, `WCU_VISUAL_STALE` | Before dispatch, the control moved, became disabled, changed identity, or its local visual snapshot became stale | Re-observe the window before acting |
| `INPUT_FOCUS_CHANGED` | Focus changed before typing; no text was typed | Focus the target again, then type |
| `INPUT_TEXT_INCOMPLETE` | The text was not completely written | Check what is already in the input box before retrying; part of it may have been typed |
| `WINDOW_TARGET_AMBIGUOUS` | Several windows match | Name the window with the `nativeWindowHandle` from `list_windows` |
| `ELEMENT_ACTION_UNSUPPORTED` | The control does not support this action (for example, it cannot expand or scroll into view) | Use the default action, a click, or scroll its container |
| `ELEMENT_OFFSCREEN` | The control is outside the visible screen area | Scroll to the control first, then act |
| `ELEMENT_READ_ONLY` | The input box is read-only | Use an editable field |
| `SET_VALUE_UNSAFE_SELECT_ALL` | Blocked `Ctrl+A` full replacement on a spreadsheet, document, editor, or terminal | Use `type_text`, or explicitly pass `allowSelectAll: true` when intended |
| `IM_NEWLINE_SEND_GUARDED`, `IM_SEARCHBOX_MULTILINE_BLOCKED` | Blocked an accidental-send newline chord in an IM app, or multiline text in an IM search box | Send multiline text in a single `type_text` call, or focus the chat message box first |
| `OBSERVATION_TOKEN_STALE` | The observation has expired | Observe again and act on the new result |
| `WCU_DISPLAY_TOPOLOGY_CHANGED` | Monitor topology or HDR display configuration changed while capturing a screenshot (`v0.7.3`, `#235`/`#237`) | Observe or take the screenshot again after display changes settle |

## Low disruption and the hidden desktop

| Code | Meaning | What to do |
|---|---|---|
| `WCU_USER_INPUT_HELD` | You held a key or mouse button for more than 10 seconds; this step was not sent | Release and try again, or use an element action that needs no real input |
| `WCU_USER_FULLSCREEN` | You are using a full-screen app or a slideshow (for more than 20 seconds); the mouse and keyboard were not borrowed | Leave full screen and try again; element actions still work |
| `WCU_BACKGROUND_DESKTOP_LIMIT` | The window is on the hidden desktop, which real clicks, keys and pastes cannot reach | Reopen the app on your desktop with `desktop:"current"`, see [Work Modes and VMs](Work-Modes-and-VMs#hidden-desktop) |
| `WCU_BACKGROUND_DESKTOP_TARGET_REQUIRED` | A window on the hidden desktop must be named | Pass the `nativeWindowHandle` from `list_windows` |

## Launching programs

| Code | Meaning | What to do |
|---|---|---|
| `LAUNCH_COMMAND_REFUSED` | Tried to start a command interpreter or script host (cmd, PowerShell, wscript and so on) with arguments | Such programs can only start without arguments; use DSH's own command tool to run commands |
| `LAUNCH_NOT_FOUND` | The program cannot be found | Give the full program path or the installed app's AppUserModelID |
| `LAUNCH_AMBIGUOUS` | The name matches several installed apps | Use the AppUserModelID or the full path |
| `LAUNCH_POLICY_DENIED` | A policy refused the launch, for example a network path | Put the program on a local path |
| `LAUNCH_SHELL_FAILED` | Launching needs an interactive Explorer desktop | Make sure you are signed in to the desktop and Explorer is running |

## Cross-lane artifacts and OS dialogs

| Code | Meaning | What to do |
|---|---|---|
| `WCU_ARTIFACT_TOCTOU_CHANGED` | A registered `$artifact:<id>` file changed on disk (identity or streaming SHA-256 mismatch) before cross-lane reuse | Run `tools` `reverify_artifact` or re-register the file before passing it across lanes |
| `WCU_ARTIFACT_FILE_TOO_LARGE` | File exceeds the 256 MiB streaming SHA-256 artifact limit | Transfer this file manually |
| `WCU_ARTIFACT_HARDLINK_FORBIDDEN`, `WCU_ARTIFACT_SYMLINK_FORBIDDEN`, `WCU_ARTIFACT_NTFS_ADS_FORBIDDEN` | Artifact path uses multiple hardlinks, a symlink/junction, or NTFS Alternate Data Streams (`:`) | Copy to a plain regular local file before registering |
| `WCU_ARTIFACT_CLOUD_PLACEHOLDER` | File is an unhydrated cloud placeholder (such as OneDrive Files On-Demand) | Download/hydrate the file locally in File Explorer before registering |
| `WCU_ARTIFACT_EXECUTABLE_FORBIDDEN` | File extension is one of the 45 blocked executable, script, or macro extensions | Automated cross-lane transfer is blocked; handle the file manually |
| `WCU_ARTIFACT_NOT_FOUND`, `WCU_ARTIFACT_OUTSIDE_ALLOWED_ROOTS`, `WCU_ARTIFACT_SESSION_MISMATCH` | Artifact file is missing/expired, outside allowed roots, or belongs to another session | Confirm the download or save finished in an allowed folder and register again |
| `BROWSER_OS_DIALOG_OPEN` | A browser-triggered native Windows file/print dialog (`#32770` or WPS Qt dialog) holds the 120 s focus mutex and blocks browser calls | Handle the dialog via the desktop lane or `batch` `bridge_wait_dialog` |
| `WCU_NATIVE_DIALOG_PATH_DENIED` | Path passed to a `#32770` native OS file dialog violated the path fence (e.g. one of the 45 blocked executable/macro extensions or a disallowed folder) | Use a regular non-executable path inside an allowed folder |
| `BRIDGE_DIALOG_STILL_OPEN` | The native OS dialog remained open after confirm or cancel (for example, an overwrite or validation prompt) | Inspect `snapshot.nativeDialog` read-only before deciding the next step |

## Loop circuit breakers, backtracking, and batch guards

| Code | Meaning | What to do |
|---|---|---|
| `BROWSER_LOOP_CIRCUIT_BREAKER` | Repeated browser actions had no effect, tripping the circuit breaker | Stop repeating; inspect the current page read-only, backtrack, or choose another path |
| `DESKTOP_LOOP_CIRCUIT_BREAKER` | Repeated desktop actions had no effect, tripping the circuit breaker | Inspect the current window, backtrack, or try a different control |
| `CROSS_LANE_LOOP_CIRCUIT_BREAKER` | Browser and desktop actions alternated without making progress | Inspect state on both lanes or backtrack to a safe checkpoint |
| `WCU_DEAD_END_LOOP`, `STATE_CYCLE_DETECTED`, `DEAD_END_ACTION_BLOCKED` | The state graph detected a repeating state cycle or known dead-end action | Try a different control or backtrack instead of repeating |
| `BACKTRACK_LIMIT_EXCEEDED` | Automatic `batch` `backtrack` exceeded the hard maximum of 5 steps | Reduce the step count, pick a nearer checkpoint, or inspect current state |
| `BACKTRACK_IRREVERSIBLE_BARRIER` | Backtracking hit a recorded irreversible action and stopped | Do not auto-backtrack past it; inspect current state or ask the user how to proceed |
| `TRANSITION_MISMATCH` | Inline `expectEffect` did not match the observed post-action transition (such as an unexpected redirect or modal) | Inspect read-only or backtrack to a safe checkpoint |
| `WCU_PRECONDITION_FAILED` | A batch `precondition` did not match current state; zero actions ran | Re-observe and satisfy the precondition before retrying |
| `BATCH_PARALLEL_IMAGE_BUDGET_EXCEEDED` | A read-only `batch` with `parallel: true` exceeded the inline image count or decoded byte budget | Split the batch, retry rejected tabs with `skipIfUnchanged: false`, or use `WCU_IMAGE_MODE=file` |
| `BROWSER_LOCATE_PROBE_INCOMPLETE`, `BATCH_TARGET_TRUNCATED`, `BATCH_TARGET_NOT_FOUND` | Batch target probing hit its frame/traversal budget before confirming uniqueness or `last`/`nth`, or found no match | Narrow the target query or re-observe before retrying |

## Browser

### Tabs and elements

| Code | Meaning | What to do |
|---|---|---|
| `BROWSER_LANE_UNAVAILABLE` | The browser lane is unavailable (for example, turned off by an environment variable) | Check the settings and `WCU_BROWSER_LANE` |
| `BROWSER_TAB_NOT_FOUND` | The tab ID is invalid. All tab IDs change after the plugin service restarts | Get them again with `list_windows` |
| `BROWSER_TAB_CLOSED` | The tab was closed during the action | Open the page again |
| `BROWSER_TAB_CRASHED` | The page crashed | Reload the URL, then act |
| `BROWSER_ELEMENT_STALE` | The element ID comes from an earlier page; the page has navigated | Read the page again and use the new ID |
| `BROWSER_ELEMENT_COVERED` | Another element would catch this click (for example, an overlay) | Close the covering element first |
| `BROWSER_ELEMENT_DISABLED` | The element is disabled and does not respond to clicks | Meet the condition that enables it first |
| `BROWSER_ELEMENT_NOT_VISIBLE` | The element or click point is not in the visible area | Scroll, then try again |
| `BROWSER_NOT_EDITABLE` | The field is disabled or read-only | Use an editable field |
| `BROWSER_NOT_FOCUSABLE` | The element cannot take focus | Click it instead |
| `BROWSER_NO_FOCUSED_FIELD` | No editable field has focus for typing | Click or focus the input box first |
| `BROWSER_OPTION_NOT_FOUND` | The drop-down has no matching option | Read the options again |
| `BROWSER_OPTION_DISABLED` | The option is disabled | Choose another option |
| `BROWSER_VALUE_REJECTED` | The browser does not accept the value (such as a badly formatted date or number); the field keeps its old value | Use the format the field expects |
| `BROWSER_DIALOG_OPEN` | The page opened a dialog; other actions fail until it is handled | Accept it with Enter or dismiss it with Esc |
| `BROWSER_UI_SHORTCUT` | Shortcuts for the browser window itself are not available | Use the dedicated actions for the address bar, new tabs, closing windows and so on |
| `BROWSER_CLIPBOARD_SHORTCUT` | Copy, cut and paste shortcuts cannot be used in pages | Use `type_text` or `set_value` |
| `BROWSER_INTERNAL_PAGE`, `RESTRICTED_PAGE` | Browser-internal pages (such as settings) or restricted Mozilla pages on Firefox (`addons.mozilla.org`, `accounts.firefox.com`) cannot be operated | Use an ordinary web page |
| `BROWSER_NAVIGATION_FAILED` | Opening the URL failed | Check the URL and the network |
| `BROWSER_TIMEOUT` | Starting the browser or an action timed out | See the table in [Browser Control](Browser-Use#firefox-family-experimental) |
| `COORDINATE_AMBIGUOUS_MICROTARGET` | Multiple tiny interactive controls crowd the target CSS coordinate (also flagged by `element_info`) | Zoom in on the region or target an explicit `elementId` |
| `BROWSER_VIEWPORT_CHANGED`, `BROWSER_VIRTUAL_ROW_RECYCLED` | Viewport layout shifted (`viewportFingerprint`) or a virtual-list row was recycled (`expectRow`) since observation | Re-observe the page before acting |
| `BROWSER_NETWORK_UNAVAILABLE` | Browser network monitoring is unavailable for `wait_for` `network_idle` / `network_status` | Fall back to `element`, `text`, or `url` waits |
| `USER_TAB_CLOSE_FORBIDDEN` | Closing a user-owned tab is forbidden | Leave the user tab open; only plugin-opened tabs can be closed automatically |
| `TAB_APPROVAL_REQUIRED`, `TAB_READ_ONLY_BORROW`, `TAB_LEASED_BY_OTHER_SESSION` | The user tab needs permission, is borrowed under a **Read-only** (`read_only`) lease, or is leased by another session (sanitized across CDP, Firefox extension, and broker exits in `v0.7.3` with zero foreign `hostSessionId` leakage) | Grant access in the extension, request **Read and write** access, or open a `new-tab` / wait for the other session to release the tab |

### Connections, extension versions, and profiles

| Code | Meaning | What to do |
|---|---|---|
| `PIPE_ACCESS_DENIED` (`Win32 Error 5` / `EACCES`) | The extension native host was denied access to the local Windows named pipe. Starting in `v0.7.1` (`#187`, `#188`), elevated primary servers append only the minimal current-user client read/write ACE (`0x0012019B`, excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, `WRITE_OWNER`, and never granting `Everyone`/`Anonymous` write access; standard non-elevated servers short-circuit). Remaining denials usually indicate cross-account or stale elevated processes | Open **Service status → Show details → Local extension connection** in Settings (or run `/wincu doctor` to check **Connection diagnostics** Layer 2) for boolean elevation status and redacted privilege-mismatch guidance (without auto-modifying NTFS directory ACLs), fully quit elevated or stale processes, restart both browser and client under the same standard user account, and click **Repair local connection config** if needed (never loosen pipe ACLs to `Everyone`) |
| `EXTENSION_UPGRADE_REQUIRED` | Connected Computer Use Win Browser Connector is `0.1.2`, which does not support multi-client Named Pipe Broker reuse (basic single-client control still works) | Update to `0.2.0+` (`0.2.1` recommended): `0.2.1` is live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (Firefox 142+ `computer-use-win@computeruse.win`, also installable offline via the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi); unsigned ZIP / `about:debugging` is for temporary debugging only), and rolling out on Microsoft Edge Add-ons and the Chrome Web Store (`0.2.0` remains live and compatible with `v0.7.3`) |
| `BROWSER_EXTENSION_UPGRADE_REQUIRED` | Task-scoped tab borrowing (`tools` `browser_borrow` / `browser_return`) requires Computer Use Win Browser Connector `0.2.0+` | Update to extension `0.2.0+` (`0.2.1` recommended) and reconnect (`0.2.1` live on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/) / signed `.xpi`; Edge Add-ons and Chrome Web Store `0.2.0` live & rolling out `0.2.1`) |
| `BROWSER_DISCONNECTED` | The connection to the browser was lost | Open the page again; the extension reconnects automatically, or click **Reconnect now** in the popup |
| `BROWSER_PROCESS_EXITED` | The dedicated DSH browser process exited (not a network problem) | Open it again with `new-tab`; kept sign-ins are not lost |
| `BROWSER_ATTACH_UNAVAILABLE` | This browser cannot be connected through remote debugging | Use the browser extension instead |
| `BROWSER_ATTACH_NAT_UNREACHABLE` | In `nat` networking mode, WSL cannot reach the Windows browser | Switch to `mirrored` networking mode, or use the dedicated DSH browser |
| `BROWSER_PROFILE_IN_USE` | Another browser process is using the profile folder | End that browser's process in Task Manager and try again |
| `BROWSER_PROFILE_BUSY` | Another plugin service is using this Firefox profile | End the other session and try again |
| `BROWSER_POLICY_BLOCKED` | An enterprise policy turned off developer tools, so the plugin cannot control this browser | Remove the policy or use another browser |
| `BROWSER_ENGINE_MISMATCH` | The given program is not the expected kind of browser | Check the browser path |
| `BROWSER_BIDI_UNSUPPORTED` | The dedicated browser's experimental headless Firefox WebDriver BiDi lane (distinct from Firefox 142+ Browser Connector `0.2.0`) does not support this action yet (such as file choosers, `thenKeys`, or batch `target`) | Use local Firefox 142+ Browser Connector `0.2.0`, Chrome, or Edge instead |
| `BROWSER_DISPLAY_UNAVAILABLE` | There is no WSLg in WSL, so the browser window cannot be shown | Turn off **Show dedicated browser window** to run headless |
| `BROWSER_VISIBILITY_CONFLICT` | Another DSH session is using the same kept profile with a different **Show dedicated browser window** setting | End that session or make the settings match |
| `BROWSER_SIGNIN_POLICY_CONFLICT` | Another session is using the same browser with a different **Keep sign-ins** setting | End that session or make the settings match |
| `BROWSER_KEPT_PROFILE_UNSUPPORTED_IN_WSL` | Keeping sign-ins is not supported in WSL yet | Turn off **Keep sign-ins** |
| `BROWSER_SIGNIN_ALLOWLIST_UNSUPPORTED_IN_FIREFOX` | The dedicated browser's experimental Firefox WebDriver BiDi mode does not support **Selected sites** allowlist isolation | Use local Firefox 142+ Browser Connector `0.2.0`, Chrome, or Edge, or set the keep scope to **All sites** |
| `WCU_BROWSER_SIGNIN_APPLYING` | Tightened sign-in settings are being applied, and browser actions pause meanwhile | Wait a moment and try again |

## Virtual machines

### Hyper-V

| Code | Meaning | What to do |
|---|---|---|
| `WCU_HYPERV_UNAVAILABLE` | Hyper-V is not turned on, or DSH is not running on Windows | See [setup step 1](Work-Modes-and-VMs#hyper-v) |
| `WCU_HYPERV_PERMISSION` | Your account cannot manage Hyper-V | Join the Hyper-V Administrators group, then sign out and back in |
| `WCU_HYPERV_VM_UNKNOWN` | The VM named in Settings cannot be found | Check the VM name |
| `WCU_HYPERV_VM_UNAVAILABLE` | The VM cannot be started from its current state | Start it in Hyper-V Manager |
| `WCU_HYPERV_DESKTOP_REQUIRED` | The target system has no desktop signed in with this account | Sign in to the desktop with the configured account and stay signed in |
| `WCU_HYPERV_NODE_REQUIRED` | The target system has no Node.js 22+ | Install it, then click **Configure connection** again |
| `WCU_HYPERV_CONFIG_REQUIRED` | The connection is not configured yet | Click **Configure connection** in Settings |
| `WCU_HYPERV_WRONG_SESSION` | The worker did not start on the chosen interactive desktop | Make sure the configured account is the one signed in |

`WCU_HYPERV_DESKTOP_REQUIRED` and `WCU_HYPERV_NODE_REQUIRED` are also used for VirtualBox and remote Windows.

### Windows Sandbox

| Code | Meaning | What to do |
|---|---|---|
| `WCU_WSB_HOME_EDITION` | Windows Home does not support Windows Sandbox | Use VirtualBox or remote Windows instead |
| `WCU_WSB_UNAVAILABLE` | Windows Sandbox is not ready yet | If you just turned it on, restart the PC first |
| `WCU_WSB_NODE_REQUIRED` | This PC has no Node.js 22+ | Install Node.js 22+ on this PC |
| `WCU_WSB_ALREADY_RUNNING` | A Windows Sandbox is already open | Save the files you need, close it, then try again |
| `WCU_WSB_BOOT_TIMEOUT` | The sandbox was not ready in time | On first use, wait for Windows to finish installing the sandbox client, then try again |

### VirtualBox

| Code | Meaning | What to do |
|---|---|---|
| `WCU_VBOX_UNAVAILABLE`, `WCU_VBOX_VERSION` | VirtualBox is not installed, or older than 7.2 | Install Oracle VirtualBox 7.2+ and refresh the list |
| `WCU_VBOX_ADDITIONS` | The guest has no Guest Additions, or its service is not running | Install them and restart the guest, or start VBoxService in the guest |
| `WCU_VBOX_NOT_RUNNING` | The selected VM is not running | Start the VM and sign in to the Windows desktop |

### Remote Windows (WinRM)

| Code | Meaning | What to do |
|---|---|---|
| `WCU_REMOTE_HOST_REQUIRED` | No remote address was entered | Enter an IP or computer name, optionally with `:port` |
| `WCU_REMOTE_UNREACHABLE` | The address cannot be reached | Make sure the target is on, the address is right, and WinRM is turned on |
| `WCU_REMOTE_TRUST` | This PC does not trust the address yet | Add the address to this PC's WinRM TrustedHosts |
| `WCU_REMOTE_CLIENT` | The WinRM service on this PC is not running | Start the WinRM service on this PC |
| `WCU_REMOTE_ACCESS_DENIED` | The target refused the WinRM session | Check the account's PowerShell remoting permissions, see [Remote Windows](Work-Modes-and-VMs#remote-windows-winrm-experimental) |

## Workflows and task notes

| Code | Meaning | What to do |
|---|---|---|
| `WORKFLOW_PAGE_DRIFT` | The current site or path differs from the recording, so the workflow stopped | Check the page, then record again or finish by hand |
| `WORKFLOW_TARGET_NOT_FOUND` | No unique target element was found, so nothing was clicked | The page may have changed; record again |
| `WORKFLOW_MANUAL_BARRIER` | Reached a step you must handle yourself, such as a password, verification code or CAPTCHA | Finish this step by hand |
| `WORKFLOW_ARTIFACT_AMBIGUOUS` | Multiple candidate downloads/artifacts matched a dynamic `$artifact:download_N` workflow slot (for example, multi-tab competition) | Bind an explicit `artifactId` or originating tab before retrying |
| `WORKFLOW_STEP_UNCONFIRMED` | A workflow write step finished without confirmed evidence, halting dependent steps | Inspect the current screen read-only before deciding whether to resume or re-pin |
| `WORKFLOW_DISABLED` | The workflow is disabled | Enable it again under **Settings → Computer Use → Advanced → View notes and workflows → Workflows & recipes** |
| `WORKFLOW_RECORDING_REQUIRES_VISIBLE_BROWSER` | A headless browser cannot record | Turn on **Show dedicated browser window** |
| `WORKFLOW_EXTENSION_UPDATE_REQUIRED` | The browser extension is too old | Update to extension `0.1.2` or `0.2.0` |
| `TEST_CASE_NOT_FOUND` | No workflow has this name | Check the name |
| `TEST_CASE_TARGET_CHANGED` | The target window or page differs from when it was saved | Check the target, then retry or save again |
| `TEST_CASE_STEP_FAILED` | A step in the workflow failed | Look at the step details |
| `EXPERIENCE_BUSY` | The task note files are being written | Try again later; if it persists, see [Workflows and Task Notes](Workflows-and-Learning) |

## Updates and the backend

| Code | Meaning | What to do |
|---|---|---|
| `UPDATE_LOCKED` | Another program is using the plugin folder, so the update did not start | Save your work first, close any File Explorer windows showing the plugin folder, quit and reopen DSH, then try again |
| `UPDATE_RECOVERY_REQUIRED` | The update was interrupted and the old version could not be fully restored | Keep the backup location shown on the settings page and [report it](Reporting-Issues) |
| `NPM_CHECK_FAILED` | Checking npm for a new version failed | Check the network and try again, or [update from the terminal](Installation-and-Updates#update-from-the-terminal-and-in-place-standalone-upgrades) |
| `WCU_BACKEND_STARTUP_FAILED` | The PowerShell desktop backend failed to start | See [Troubleshooting](Troubleshooting#the-desktop-backend-wont-start) |
| `WCU_BACKEND_TIMEOUT` | The Windows UIA desktop backend timed out before confirming target state | Inspect the window with `list_windows` or `screenshot` before retrying |

## Related pages

[Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Reporting Issues](Reporting-Issues)
