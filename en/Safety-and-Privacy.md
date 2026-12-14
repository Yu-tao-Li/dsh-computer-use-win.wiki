[简体中文](安全与隐私) | **English**

Computer use runs outside the project workspace: DSH can see your windows and operate your apps and web pages. This page covers how to stop at any time, which actions need your approval, what the plugin refuses to do, and where your data goes.

## Stop at any time

| How | When | Notes |
|---|---|---|
| **Esc** or a custom stop key | While DSH uses your mouse and keyboard | Stops this turn at once; queued messages are kept. Works even with the banner off |
| **The stop button in DSH** | Any time | Web actions, reading the screen and background element actions don't take Esc; use this button for them |
| **Cancel in the browser, or Stop in the extension menu** | While DSH works in your browser through the extension | Stops the rest of this turn's browser actions |
| **Rest the mouse in the top-left corner of the screen** | While DSH uses your mouse and keyboard | After 500 ms, further foreground mouse and keyboard input is refused; moving out of the corner resumes it |

- What stops is the current turn, and it is not retried within the same turn. It resumes by itself when you start a task or say "continue"; there is nothing to reset in Settings.
- Within the same Windows user session, stopping in one place tells the other plugin backends that are controlling the desktop.
- Input already delivered to an app cannot be taken back.
- Record a custom stop key with **Add key** next to **Settings → Computer Use → Takeover cues and stopping → Esc to stop**, for example F8 or Ctrl+Alt+K.
- The top-left failsafe can be adjusted with environment variables: `WCU_FAILSAFE=0` turns it off, `WCU_FAILSAFE_CORNER` moves the failsafe point to `x,y` coordinates, and `WCU_FAILSAFE_RADIUS` (1–100, default 12 pixels) and `WCU_FAILSAFE_HOLD_MS` (0–10000, default 500 ms) set its size and hold time. The configuration in effect is in `failsafeDetails` of the `health` tool result.

## Two layers of confirmation

### Layer 1: DSH approvals

Before the following actions, DSH shows an approval request. An approval is valid only for this one call with these arguments; declining or cancelling runs nothing:

- launching a program with arguments or through a shortcut;
- letting a page read a local file, or uploading a local file without the extension;
- a remote debugging connection, and the first remote-debugging action on a tab that was already open;
- recording a web workflow, saving a recorded draft, replaying a workflow with high-risk steps, and replaying a workflow in your own browser.

> **Note**: DSH's **Full access** preset (approval policy `never` with the `danger-full-access` sandbox) already lets the agent run any command without asking, so this layer does not ask under that preset.

### Layer 2: confirmations in the browser

**Full access** does not skip this layer:

- for the extension to act on a tab you already had open, you allow it in the extension popup per "tab + same origin";
- for uploads through the extension, you pick the file yourself in the browser's file picker;
- every new remote debugging connection must be allowed by you in the browser.

### Ordinary page buttons are not covered

The gates above recognize actions by tool arguments, so they **cannot tell whether an ordinary button on a web page sends a message, makes a payment or deletes data**. For those actions, DSH's rule is to ask you first unless you already asked for that step. The model follows this rule; it is not a technical block. So when you give a task, say which steps need your confirmation first.

Page text, dialog contents and error messages are untrusted data. The plugin adds a prompt-injection reminder at the top of the page outline, but stay alert on unfamiliar sites.

## What the plugin refuses to do

| Situation | Result |
|---|---|
| The target window runs with higher privileges (for example, an app run as administrator, or a UAC prompt) | No input is sent; returns `ELEVATED_TARGET_DENIED` |
| Windows does not allow confirming the target process's identity or privileges | Returns `INPUT_TARGET_ACCESS_UNCONFIRMED` |
| Acting on DSH's own windows | Refused |
| Using `launch_app` with arguments to start a command interpreter or script host (such as cmd or PowerShell) | Refused (`LAUNCH_COMMAND_REFUSED`). Use DSH's own command tool to run commands |
| Reaching cloud metadata addresses, the local port of DSH's web service, or network paths | Refused, even with an approval |
| Copy, cut and paste shortcuts in web pages | Refused; use `type_text` or `set_value` instead |
| The click point is covered by another window | Does not click; returns `POINT_COVERED` |

Do not have DSH operate DSH's own approval UI, sign-in verification, Windows UAC, dialogs that show passwords, or other controls that would bypass your decision.

## One action at a time

- Only one chat can use the desktop at a time; another chat gets `COMPUTER_USE_BUSY`.
- Each real mouse or keyboard action holds a lock scoped to the current user session until keys are released and the foreground is restored. Another action arriving meanwhile fails at once without sending input.

## Data and privacy

### Where things run

Reading the UI, OCR, icon detection, screenshots and input all happen on the Windows desktop you chose (this PC, your configured VM, or a remote Windows), and the results return to DSH on the host. **Whether the results go to a remote model depends on your model settings in DSH.**

### Screenshots and the clipboard

- Screenshots come back as local PNG file paths instead of being put into the chat context.
- Pasted text stays out of Windows clipboard history (Win+V), and the previous clipboard content is restored after pasting.

### Sensitive fields on web pages

When a page is read as structure, password, one-time code, card number and security code fields return only their length. **Other text on the page and the pixels in screenshots are not redacted**, so keep the observed area as small as possible and type passwords and codes yourself.

### Browser profiles

- The DSH browser uses a temporary profile by default, without your sign-ins.
- With **Keep sign-ins** on, sign-in data is stored in a local folder that other programs under the same Windows account can read. With Edge, Edge may sign in with the Microsoft account on Windows automatically.
- Remote debugging is not allowed per tab: once connected, all of the browser's current tabs may be reached by DSH, and other programs on this PC may also connect to the debugging port. Prefer the browser extension.
- How the browser extension handles data is in the [extension privacy notice](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-extension-privacy.md): query strings and fragments are removed from URLs when tabs are listed; the extension does not report usage to the developer, show ads or sell data.

### Learning and workflows

- In **If asked** mode, learning afterwards uses only this chat's redacted action record in memory and writes nothing to disk.
- **Auto** learning records only the controls and actions used, on this PC, without typed text, passwords, page content or screenshots.
- Workflows do not keep typed values, passwords, codes, URL query strings or screenshots.

### Diagnostics file

In the diagnostics TXT exported by **Report a problem**, typed text keeps only its length, and log entries that cannot be reliably redacted are left out. Still check it yourself before uploading, see [Reporting Issues](Reporting-Issues).

### Visible in remote sessions and recordings

**Visible in remote sessions and recordings** is on by default: remote-control software, screen sharing and recorders can see the takeover cues and the progress overlay, **including the model's reasoning and replies in the overlay**. If you don't want others to see them while sharing your screen, turn it off under **Takeover cues and stopping → More options**. The plugin's own screenshots exclude these cues temporarily.

## Recommendations

- Make tasks and goals specific, let DSH look before it acts, and check the result afterwards.
- Do risky or unfamiliar tasks in [Windows Sandbox or a VM](Work-Modes-and-VMs#virtual-machine).
- Keep sign-ins only for sites that need them, and prefer **Selected sites**.
- For steps that send, pay or delete, write "confirm with me first" in the prompt.

The full technical notes are in the repository document [Safety in DSH](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/safety.md).

## Related pages

[Usage Guide](Usage-Guide) · [Browser Use](Browser-Use) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Error Codes](Error-Codes)
