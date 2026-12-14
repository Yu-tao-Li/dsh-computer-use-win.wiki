[简体中文](错误码速查) | **English**

When a tool fails, its result starts with an upper-case error code, for example `COMPUTER_USE_BUSY: …`. The agent handles most errors itself (observing again, trying another way, or asking you for help), and you can also see them in the step details of the chat and in the diagnostics TXT. Press Ctrl+F and search for the code.

This page lists common error codes by category. For codes not listed here, see the repository document [MCP tools](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/mcp-tools.md), or [report a problem](Reporting-Issues).

## Stopping and concurrency

| Code | Meaning | What to do |
|---|---|---|
| `COMPUTER_USE_STOPPED_BY_USER` | You pressed Esc, the stop key or Stop in the extension; the rest of this turn's actions are not run | It resumes by itself when you start a task or say "continue" |
| `COMPUTER_USE_CANCELLED` | DSH cancelled this call before it finished | Usually nothing to do |
| `COMPUTER_USE_BUSY` | Another chat is using the desktop, or a batch is still running | Wait for it to finish, or stop it first |
| `COMPUTER_USE_INPUT_UNAVAILABLE` | Windows refused the mouse or keyboard input, and the action was not replayed | Make sure the desktop is not locked and not on a secure desktop such as UAC, then observe again and retry |
| `COMPUTER_USE_PREVIOUS_INPUT_INTERRUPTED` | The previous input process exited unexpectedly | Observe the desktop again before acting; do not replay earlier input |

## Settings and arguments

| Code | Meaning | What to do |
|---|---|---|
| `TOOL_DISABLED_IN_SETTINGS` | This tool is turned off under **Tool loading** | Tick it again in Settings; the agent cannot turn it on for you |
| `INVALID_ARGUMENTS` | The arguments don't match the tool definition | Usually corrected by the agent. Also appears when `vision: true` is passed without **Local icon detection** turned on |
| `WCU_BROWSER_DISABLED` | The **Browser Use** main switch is off | Turn it on in Settings, or use `/wincu browser on` in the chat |

## Permissions and approvals

| Code | Meaning | What to do |
|---|---|---|
| `WCU_POLICY_DENIED` | A safety policy refused the action, for example a disallowed address, file or tab | Try another way; standalone MCP users can configure allowed folders, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |
| `WCU_APPROVAL_REQUIRED` | This step needs your approval in DSH, which it did not get | Approve the request in DSH and try again |
| `WCU_APPROVAL_STATE_UNAVAILABLE` | The approval state is temporarily unavailable; nothing was run | Try again later |

## Desktop input

| Code | Meaning | What to do |
|---|---|---|
| `POINT_COVERED` | Another program's window covers the click point; no click was made | Move the covering window, or use an element action |
| `ELEMENT_POINT_COVERED` | The click point belongs to another control; no click was made | Observe again, then act |
| `ELEVATED_TARGET_DENIED` | The target window has higher privileges (such as an app run as administrator, or UAC); no input was sent | The plugin does not operate windows with higher privileges; do this step yourself |
| `INPUT_TARGET_ACCESS_UNCONFIRMED` | Windows does not allow confirming the target process's identity or privileges | Same as above |
| `INPUT_TARGET_UNAVAILABLE` | The target process cannot be found | Observe again and make sure the window still exists |
| `HOST_INPUT_DENIED` | The target is DSH itself or one of the plugin's helper windows | The plugin does not operate DSH itself |
| `INPUT_FOCUS_CHANGED` | Focus changed before typing; no text was typed | Focus the target again, then type |
| `INPUT_TEXT_INCOMPLETE` | The text was not completely written | Check what is already in the input box before retrying; part of it may have been typed |
| `WINDOW_TARGET_AMBIGUOUS` | Several windows match | Name the window with the `nativeWindowHandle` from `list_windows` |
| `ELEMENT_ACTION_UNSUPPORTED` | The control does not support this action (for example, it cannot expand or scroll into view) | Use the default action, a click, or scroll its container |
| `ELEMENT_OFFSCREEN` | The control is outside the visible screen area | Scroll to the control first, then act |
| `ELEMENT_READ_ONLY` | The input box is read-only | Use an editable field |
| `OBSERVATION_TOKEN_STALE` | The observation has expired | Observe again and act on the new result |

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
| `BROWSER_INTERNAL_PAGE` | Browser-internal pages (such as settings) cannot be operated | Use an ordinary web page |
| `BROWSER_NAVIGATION_FAILED` | Opening the URL failed | Check the URL and the network |
| `BROWSER_TIMEOUT` | Starting the browser or an action timed out | See the table in [Browser Use](Browser-Use#firefox-family-experimental) |

### Connections and profiles

| Code | Meaning | What to do |
|---|---|---|
| `BROWSER_DISCONNECTED` | The connection to the browser was lost | Open the page again; the extension reconnects by itself |
| `BROWSER_PROCESS_EXITED` | The DSH browser process exited (not a network problem) | Open it again with `new-tab`; kept sign-ins are not lost |
| `BROWSER_ATTACH_UNAVAILABLE` | This browser cannot be connected through remote debugging | Use the browser extension instead |
| `BROWSER_ATTACH_NAT_UNREACHABLE` | In `nat` networking mode, WSL cannot reach the Windows browser | Switch to `mirrored` networking mode, or use the DSH browser |
| `BROWSER_PROFILE_IN_USE` | Another browser process is using the profile folder | End that browser's process in Task Manager and try again |
| `BROWSER_PROFILE_BUSY` | Another plugin service is using this Firefox profile | End the other session and try again |
| `BROWSER_POLICY_BLOCKED` | An enterprise policy turned off developer tools, so the plugin cannot control this browser | Remove the policy or use another browser |
| `BROWSER_ENGINE_MISMATCH` | The given program is not the expected kind of browser | Check the browser path |
| `BROWSER_BIDI_UNSUPPORTED` | The Firefox lane does not support this action yet (such as file choosers) | Use Chrome or Edge instead |
| `BROWSER_DISPLAY_UNAVAILABLE` | There is no WSLg in WSL, so the browser window cannot be shown | Turn off **Show window** to run headless |
| `BROWSER_VISIBILITY_CONFLICT` | Another DSH session is using the same kept profile with a different **Show window** setting | End that session or make the settings match |
| `BROWSER_SIGNIN_POLICY_CONFLICT` | Another session is using the same browser with a different **Keep sign-ins** setting | End that session or make the settings match |
| `BROWSER_KEPT_PROFILE_UNSUPPORTED_IN_WSL` | Keeping sign-ins is not supported in WSL yet | Turn off **Keep sign-ins** |
| `BROWSER_SIGNIN_ALLOWLIST_UNSUPPORTED_IN_FIREFOX` | Firefox does not support **Selected sites** | Use Chrome or Edge, or set the keep scope to **All sites** |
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

## Workflows and learning

| Code | Meaning | What to do |
|---|---|---|
| `WORKFLOW_PAGE_DRIFT` | The current site or path differs from the recording, so the workflow stopped | Check the page, then record again or finish by hand |
| `WORKFLOW_TARGET_NOT_FOUND` | No unique target element was found, so nothing was clicked | The page may have changed; record again |
| `WORKFLOW_MANUAL_BARRIER` | Reached a step you must handle yourself, such as a password, verification code or CAPTCHA | Finish this step by hand |
| `WORKFLOW_DISABLED` | The workflow is disabled | Enable it again under **Settings → Advanced → View** |
| `WORKFLOW_RECORDING_REQUIRES_VISIBLE_BROWSER` | A headless browser cannot record | Turn on **Show window** |
| `WORKFLOW_EXTENSION_UPDATE_REQUIRED` | The browser extension is too old | Update to extension 0.1.2 or later |
| `TEST_CASE_NOT_FOUND` | No workflow has this name | Check the name |
| `TEST_CASE_TARGET_CHANGED` | The target window or page differs from when it was saved | Check the target, then retry or save again |
| `TEST_CASE_STEP_FAILED` | A step in the workflow failed | Look at the step details |
| `EXPERIENCE_BUSY` | The note files are being written | Try again later; if it persists, see [Upgrading to 0.6.11](Workflows-and-Learning#upgrading-to-0611) |

## Updates and the backend

| Code | Meaning | What to do |
|---|---|---|
| `UPDATE_LOCKED` | Another program is using the plugin folder, so the update did not start | Quit and reopen DSH, close File Explorer windows showing the plugin folder, then try again |
| `UPDATE_RECOVERY_REQUIRED` | The update was interrupted and the old version could not be fully restored | Keep the backup location shown on the settings page and [report it](Reporting-Issues) |
| `NPM_CHECK_FAILED` | Checking npm for a new version failed | Check the network and try again, or [update from the terminal](Installation-and-Updates#update-from-the-terminal) |
| `WCU_BACKEND_STARTUP_FAILED` | The PowerShell desktop backend failed to start | See [Troubleshooting](Troubleshooting#the-desktop-backend-wont-start) |

## Related pages

[Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Reporting Issues](Reporting-Issues)
