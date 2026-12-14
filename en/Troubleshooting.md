[简体中文](故障排查) | **English**

Find fixes by symptom. What specific error codes mean is in [Error Codes](Error-Codes); common questions are in the [FAQ](FAQ).

## Do these three things first

1. **Fully quit and reopen DSH**: right-click the tray icon, choose **Quit**, then open DSH Desktop again. If you only close the window, DSH keeps the old plugin process running in the tray.
2. **Let DSH check itself**: in a new chat, say "check whether computer use is working"; DSH calls the `health` tool to check whether the desktop tools and the browser lane are available.
3. **Export diagnostics**: click **Report a problem** at the top right of **Settings → Computer Use**. The diagnostics TXT holds the self-check results, recent tool calls and plugin logs, see [Reporting Issues](Reporting-Issues).

## Installing and updating

| Symptom | Cause and fix |
|---|---|
| The new version doesn't show after installing or updating | Most often DSH is still running the old version in the tray. Right-click the tray icon, **Quit**, reopen, and make sure you installed into the profile you use (`desktop` for the desktop app), see [Installation and Updates](Installation-and-Updates#check-the-installed-version) |
| **Update** in Settings keeps waiting for the plugin market | 0.6.4 and earlier wait for the plugin market to list the new version (24 hours after release). Run the install command in DSH Terminal instead, see [Installation and Updates](Installation-and-Updates#064-and-earlier) |
| The update says the folder is in use (`UPDATE_LOCKED`) | Quit and reopen DSH, close File Explorer windows showing the plugin folder, then try again |
| Checking for updates fails (`NPM_CHECK_FAILED`) | Check the network and try again, or [update from the terminal](Installation-and-Updates#update-from-the-terminal) |
| The **Auto-update** switch is greyed out | `dsh web` started from a command line has no package manager the plugin can use; update from the terminal |
| An update was interrupted and the old version could not be fully restored | Keep the backup location shown on the settings page and [report it](Reporting-Issues) |

## The agent can't see the computer-use tools

Check in this order:

1. **Chat switch**: if **Chat switch** is set to **Default off**, new chats start without computer use. Click the switch next to the input box, or send `/wincu desktop on`.
2. **Main switches**: when **Desktop control** or **Browser Use** is off, the matching tools are hidden. A capability turned off globally cannot be turned on in a chat.
3. **Tool loading**: with **Lazy**, there is only 1 management tool at first and the agent loads the others before using them; that is normal. With **Custom**, make sure the tools you need are ticked.
4. **The plugin is not loaded**: fully quit and reopen DSH.

If it still doesn't work, look for the **Host MCP registration** section in the diagnostics TXT:

| Field | Meaning |
|---|---|
| `configuredToolCount` | Number of tools the settings allow |
| `registeredToolCount` | Number of tools in DSH's global registry |
| `liveAdapterCount` | Number of plugin instances running in the same DSH process |
| `firstBridgeStartupMs` | Total time of the first wait for the plugin bridge to start and register tools |
| `peerMismatches` | Where the plugin's and DSH's bundled bridge package versions differ |

If DSH registered the tools but the current agent still can't see them, DSH may have filtered out global tools by agent scope or a custom preset. Please [report it](Reporting-Issues) with the diagnostics file.

## The desktop backend won't start

Symptom: every desktop tool fails, and the error contains `Backend process exited` or `WCU_BACKEND_STARTUP_FAILED stage=…`.

- The plugin runs the desktop backend on the built-in Windows PowerShell 5.1 (`%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`). Make sure it exists and is not blocked by your organization's application control policy.
- After `stage=` in the error is the stage that failed, and after the colon is the reason. Attach that line and the diagnostics TXT to your issue.
- The desktop backend runs only on Windows or WSL2; other systems return `WCU_PLATFORM_UNSUPPORTED`.

## Clicks or typing have no effect

| Symptom | Cause and fix |
|---|---|
| A click is refused (`POINT_COVERED`) | Another window covers the target point. Move the covering window and try again |
| A window cannot be operated at all (`ELEVATED_TARGET_DENIED`) | The target runs as administrator, or it is a UAC prompt. The plugin does not operate windows with higher privileges; do this step yourself |
| Chromium, Electron, WinUI and similar apps don't respond | Some windows ignore background messages. Have DSH use UI Automation controls instead, or switch to **Foreground** |
| The control tree is sparse and toolbar icons can't be found | Canvases, games, PDFs and similar UIs have no full control tree. DSH falls back to OCR automatically; for icon-heavy UIs, turn on [Local icon detection](Settings-Guide#local-icon-detection) |
| Typed text is incomplete (`INPUT_TEXT_INCOMPLETE`) | Check what is already in the input box before retrying; part of it may have been typed |
| In Low disruption, apps opened in the background don't get clicks (`WCU_BACKGROUND_DESKTOP_LIMIT`) | Apps on the hidden desktop only take element actions. When a real click is needed, open the app on your desktop with `desktop:"current"`, see [Work Modes and VMs](Work-Modes-and-VMs#hidden-desktop) |
| In Low disruption, DSH waits a while before acting | You are holding a key, have uncommitted input-method text, or are in a full-screen app; DSH waits for a safe moment, see [Borrowing the mouse and keyboard](Work-Modes-and-VMs#borrowing-the-mouse-and-keyboard) |
| It says another chat is using the desktop (`COMPUTER_USE_BUSY`) | Only one chat can use the desktop at a time. Wait for it to finish, or stop it first |

## Browser

### The extension is installed but not connected

1. Open the browser (and browser profile) where the extension is installed; the extension tries to connect by itself.
2. Click the extension icon in the browser toolbar and make sure **Let DSH control this browser** is on.
3. Check the status under **Your browser** on the settings page:
   - **Off in Edge**: the extension was turned off, for example by choosing to turn off developer-mode extensions when Edge started. Click **Turn on**.
   - **Can't connect**: the browser's connector program failed to start, or Windows application control blocked it. Click **Retry**, or use the DSH browser for now.
4. Click **Connection help** to check the browser profile and the extension switch.
5. In **Virtual machine** work mode, the extension on this PC is not connected; that is normal.

### The extension keeps showing "Waiting for DSH"

This is being tracked in [#154](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/154): the connector program started by the browser is refused (`ERROR_ACCESS_DENIED`) when it connects to the plugin's pipe, and the root cause is not confirmed yet.

1. Upgrade to 0.6.11 or later, which adds staged diagnostics.
2. While the popup shows "Waiting for DSH", click **Report a problem** to export the diagnostics TXT.
3. In #154, post only `listener.state`, the browser's `stage`, `reason`, `errorCode` and `lastHandshakeError` (if any) from the **Browser extension** section. Don't upload the full report, pipe names or keys.
4. Meanwhile, you can use the DSH browser or remote debugging instead.

### Chrome is installed in a non-standard location

From 0.6.11, Chromium browsers at a custom path also register the extension's connector program, with guidance on the settings page ([#159](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/159)). Upgrade older versions first.

### The DSH browser won't start

- After choosing **Custom** and entering the path, click **Check** to see the exact reason.
- Common reasons for the Firefox family (enterprise policy, missing VC++ runtime, Smart App Control, profile in use) are in [Browser Use](Browser-Use#firefox-family-experimental).
- For `BROWSER_PROCESS_EXITED`, have DSH open a new tab again; kept sign-ins are not lost.

### A site asks you to sign in

- The DSH browser starts without your sign-ins. Turn on **Keep sign-ins** and sign in once yourself in the blue-framed window, or use your own browser with the extension installed.
- When Edge is the DSH browser, Microsoft's own sites may already be signed in with the Microsoft account on Windows; choose Chrome if you don't want that.

### Remote debugging asks to "Allow" every time

That is the browser's security design, and the plugin cannot remember it. Restarting DSH, changing settings or updating the plugin also means connecting again. Use the browser extension instead.

## Virtual machines

- Every connection type on the settings page has **Configure connection** or **Check readiness**, whose result points to the step to fix.
- Each connection's setup steps begin with **Recommended: let DSH do it**; copy it to DSH and let it check for you.
- Common error codes are in [Error Codes](Error-Codes#virtual-machines), and setup steps in [Work Modes and VMs](Work-Modes-and-VMs#virtual-machine).

## OCR and screenshots

- OCR uses the OCR built into Windows and is tested to work under the default Windows PowerShell 5.1.
- Screenshots come back as local PNG files. When a window is covered, the screenshot result may be marked `occludedPossible`.

## Still stuck

Please [report it](Reporting-Issues) with the diagnostics TXT, the plugin version, the DSH version and steps to reproduce.
