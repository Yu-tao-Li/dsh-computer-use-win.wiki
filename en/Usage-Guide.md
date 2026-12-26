[简体中文](使用指南) | **English**

How DSH carries out a computer-use task, what appears on screen while it works, and how to use per-chat engine switching, `/wincu` commands, human handoffs, cross-lane handoff, and turn actions.

## How a task runs

Each step follows a Look → Locate → Act → Confirm loop:

| Stage | What DSH does |
|---|---|
| Look | Lists windows and tabs, reads the control tree (Windows UI Automation) or a page outline, or uses OCR and screenshots |
| Locate | Finds the button, input box, or page element to use |
| Act | Works on controls or the page directly in the background first, and briefly borrows the mouse and keyboard only when needed |
| Confirm | Attaches a delta observation or waits for the expected change, then checks the result |

Since `v0.7.0`, both web and desktop lanes return a unified four-state outcome (`confirmed` / `unconfirmed` / `pending` / `rejected`). Interactive tools support `observeAfter` for inline delta observations, paired with **13** inline `expectEffect` checks or **6** `wait_for` conditions (`window`, `element`, `text`, `url`, `network_idle`, `network_status`) to verify that the window or page actually changed. Saying **what counts as done** in your prompt remains the best way to keep verification tight.

## Tips for giving tasks

1. **State the goal and how to tell it is done.** "…then confirm that 'Settings saved' appears" is more reliable than "…then click Save".
2. **Name the window, app, or site.** For example "in the open Calculator" or "open github.com in the connected Edge".
3. **Leave web tasks to the browser lane.** With the [browser extension](Browser-Use#browser-extension-recommended) installed, web tasks run in your **Local browser** with your existing sign-ins; actions inside the page do not move the mouse or take the foreground.
4. **Combine browser and desktop steps in one task.** For example, download a CSV from a web page, check it in local Excel, and upload the saved file back—the plugin bridges files via `$artifact:` and data snippets via `$snippet:`.
5. **Hint `grid: "coords"` for pure-bitmap windows (VM / RDP / VNC).** When automating a VM console, remote desktop window, or canvas app with no accessibility tree, ask the agent to capture a screenshot with a pixel coordinate grid (`grid: "coords"`, `#165`) before clicking or dragging.
6. **Let human handoff handle sign-ins, OTPs, CAPTCHAs, and payments.** Sensitive prompts automatically pause with a **Privacy curtain** instead of hitting a 90-second tool timeout.
7. **Spell out steps that send, buy, or delete.** Rules require confirmation before high-impact actions, and Browser Connector `0.2.0` adds Class B confirmations, though the business meaning of an ordinary page button still depends on your instructions. See [Safety and Privacy](Safety-and-Privacy).
8. **Create a workflow draft in one click.** After a run succeeds, click **Create workflow draft** in the turn summary (or type `/wincu save-workflow`), review and click **Save workflow** to keep a [saved workflow](Workflows-and-Learning) and replay it by name later; when a task went smoothly, say "learn this".
9. **Pick the right Desktop mode.** The default, **Low disruption**, works in the background so you can keep using the PC; for full isolation, use a [virtual machine](Work-Modes-and-VMs).

### Example prompts

Desktop apps:

> Type "Meeting notes" in Notepad, then read the text back to confirm it was written.

> In the open Calculator, compute 25 × 4 and read the result.

Web:

> Open the browser, search for "Windows UI Automation", confirm that results appear, and summarize the key points.

> In the connected Edge, open the GitHub notifications page and list the titles of unread notifications. Do not click any button.

Desktop + Browser handoff:

> Download the latest monthly report CSV from the current web page, open it in local Excel to check the summary row, save it, and upload the updated file back on the upload page.

Pure-bitmap window (VM / RDP):

> Take a screenshot of the open RDP window with the pixel coordinate grid (`grid: "coords"`), then find and click the Connect button in the bottom-right corner.

Saved workflows:

> Save the steps you just did (fill in the city, click Save, and check for "Settings saved") as a workflow named "Save settings".

> Run the workflow "Save settings", this time with the city Harbin.

## What you see while it works

| Element | What it is | Where to set it |
|---|---|---|
| Task list | Shows this turn's tasks and current step at the bottom of the chat, plus an inline handoff card when manual input is needed. **Plan** (default) lists main tasks first; **Auto** groups consecutive actions of the same kind without extra model output. | Takeover cues and stopping → Task list |
| Progress overlay | A semi-transparent corner overlay displaying `DSH · Step N · <brief> · Thinking` (or the active client name such as `Antigravity` in standalone mode), staying 20 seconds after completion. Scales on high-DPI screens, yields to Chinese IME candidate windows, and lets you click through the overlay when locked (**Lock overlay**). | Takeover cues and stopping → Progress overlay |
| Compact takeover capsule & softer edge glow | Appears the first time a turn uses the real mouse or keyboard, alongside the DSH pointer. Press `Pause` or hover over the pause zone for 300 ms for a non-activating **Pause and take over**. Web-only work, reading the screen, and background actions do not show them. | Takeover cues and stopping |
| Shrink DSH | Only in **Foreground** desktop mode: the DSH main window shrinks to the top-right corner and restores when the turn ends. | Takeover cues and stopping → Shrink DSH |
| Blue-framed browser | The **Dedicated DSH browser** has a blue window frame; the active tab shows a blue arrow icon; a small glowing arrow on the page marks where DSH clicks. | Web and browser |
| "DSH" tab group & side panel | Through the browser extension, newly opened tabs go into a blue "DSH" tab group. Extension `0.2.0` provides a 4-tab side panel on Edge/Chrome (Live Tasks / Demo recording / Library / Access & Diagnostics; labeled **Recording** in published `0.2.0` store builds), a 3-tab sidebar on Firefox 142+ (Live Tasks / Library / Access & Diagnostics, no Demo recording), and task-scoped borrowing of existing tabs. | Web and browser → Local browser |

![The live task list at the bottom of the chat](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-task-list-en.png)

### Progress overlay

![Progress overlay while running and when finished](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-progress-overlay-hd-en.png)

- **Lock overlay, move, and resize**: click through the overlay when locked. Rest the pointer on the lock icon at the top right for about 0.4 seconds to unlock the overlay for a moment, then drag the title to move it, drag an edge to resize, or scroll the text. It locks again about 1.5 seconds after the pointer leaves. You can also click **Adjust overlay** in Settings for a 60-second adjustment preview.
- **Content**: **Source** (default) shows the existing output step by step with no extra model requests; **AI summary** sums up progress in a sentence or two (`AI summaries use additional model requests.`).
- **Opacity**: higher values make the overlay more opaque.
- **It shows only the chat currently using computer use.** When the model gives no reasoning text, it shows only the status.

## Human handoff and Privacy curtain

When a task hits a **password field, one-time code (OTP), CAPTCHA, QR sign-in, or payment step**—or when you click **Pause and take over**—it transitions to **human handoff**:

- **Detached from 90-second tool timeouts:** Waiting for your input does not expire after a 90-second MCP tool timeout, so you can sign in or verify without losing the turn.
- **Privacy curtain:** While handoff is active, page reading and screenshots are paused so passwords, verification codes, and payment details are not captured.
- **Unified controls:** Manage handoffs from the inline chat card, the global bottom dock (hidden automatically whenever the active chat already shows an inline card), the extension side panel, the `Ctrl+Shift+K` Quick Command Palette, overlay soft pause (`Pause` key or 300 ms hover), or `/wincu pause` / `/wincu resume`.
- **Read-only check before resuming:** Click **I'm done, continue** (or send the continue prompt if the turn already ended) or run `/wincu resume`. The plugin enforces a read-only check (`resuming_verify`) to verify the result before continuing without re-submitting.

## Desktop and Browser handoff (files and snippets)

When a single workflow spans both web pages and desktop apps, two cross-lane bridges keep transfers structured and safe:

- **File bridge (`$artifact:<id>`):** Browser downloads and desktop outputs are registered and passed across lanes as `$artifact:<id>`. The bridge computes a streaming full-file SHA-256 hash (up to **256 MiB**) and blocks **45** executable, script, and macro file extensions (also enforced on native `#32770` OS file dialogs). You can also convert web pages to PDF via `print_to_pdf` for downstream steps.
- **Bidirectional snippets (`$snippet:`):** Structured text or extracted data (up to **256 KiB** per snippet) passes directly between Desktop and Browser while inheriting CaMeL taint provenance, keeping large payloads out of the chat prompt while preserving cross-origin safety checks.

## After the turn

When the turn ends, the task list folds into a **step summary**: expand it to check each step, click **View screenshot** to open local screenshots, and read the final answer. Screenshots come back as local PNG files rather than base64 in the chat context.

The turn summary row also includes three action buttons:

| Button | What it does |
|---|---|
| **Copy troubleshooting summary** | Copies a redacted diagnostic summary ready to paste into an issue report |
| **Create workflow draft** | Turns the completed browser, desktop, or hybrid turn into a zero-plaintext v2 workflow draft (automatically linking downloaded `$artifact:` files) that you can review and store with **Save workflow** |
| **Export Replay Report** | Writes a self-contained, strict-CSP offline HTML report with step outcomes, Privacy curtain placeholders, and transferred file entries for offline review or troubleshooting |

![Step summary, screenshots and the final answer](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-search-steps-hd-en.png)

## Stopping and soft pause

| How | When it works | What happens |
|---|---|---|
| **Pause** key or 300 ms hover on the takeover capsule's pause zone | While takeover cues or the **Progress overlay** are shown | **Pause and take over:** pauses automation without stealing focus and opens human handoff; click **I'm done, continue** or run `/wincu resume` to continue |
| **Esc** or custom **Stop shortcut** | After the turn has used the real mouse or keyboard (still active with the takeover capsule hidden) | **Stops foreground desktop actions at once:** no automatic retry; queued messages stay, and the next task or "continue" resumes automatically |
| DSH's **Stop task** button | Any time, including web work, reading the screen, and background actions | Cancels the current turn |
| Corner failsafe | Rest the mouse in the top-left corner of the screen for 500 ms | Refuses further foreground physical input until you move the pointer away |
| **Stop all actions in this browser** (compact: **Stop all actions**; labeled **Stop** in published `0.2.0` store builds) in the extension menu, or **Cancel** on the browser's debugging bar | When working in your **Local browser** through the extension | In Edge/Chrome extension `0.2.0`, clicking **Cancel** on the debugging bar sets a connection lock (`canceledLock`) blocking reconnects until you click **Unlock connection** (labeled **Unlock and reconnect** in published `0.2.0` store builds) in the extension popup |
| **Stop this instance** / `Pause` in standalone mode | Non-DSH local `stdio` clients (e.g., Antigravity, OpenClaw, Cursor) | Stops only that client instance (physical `Esc` stays global for foreground desktop actions); resume via `wcu-settings resume --harness <id> --pid <PID>` or restart the instance |

Record an extra **Stop shortcut** with **Add key** on the **Takeover cues and stopping** card, for example `F8` or `Ctrl+Alt+K`.

## Per-chat control and engine selection

### Default-on composer switch and mutual exclusion (DSH `0.3.0-rc.3`–`0.3.0-rc.5`)

Under **Settings → Computer Use → Main switches**, per-chat control splits into **Show control button in chat** and **New chat** (`#190`, `#191`):

- **Show control button in chat:** Shows a neutral single-button control menu beside the message box. Select **Hide composer button…** in its menu to hide the button across all chats without changing permissions or engine selection, and restore it anytime under **Settings → Computer Use → Main switches → Show control button in chat**.
- **New chat:** Defaults to **Last used** (new chats carry forward the last control state and engine, starting on initially without affecting existing chats), with **Always off** optional. Upgrading to `v0.7.1` runs a one-time migration from legacy `off` or follow-global settings to **Last used** while preserving existing desktop/browser permissions, button-hide preferences, and explicit per-chat choices—and never resets later changes back to **Always off**.
- **Default control engine** (`desktopEngine`, default `wincu`) appears as a segmented switcher (`#205`, `#233`) when DSH built-in Computer Use coexists or is selected.

Because DSH `0.3.0-rc.3` through `0.3.0-rc.5` enable built-in Computer Use by default, each chat chooses **one engine only**—either **CUWin Plugin** or **DSH Official** (strictly mutually exclusive):

- **Top-level master toggle (`Computer Use`) states:** `On`, `No control enabled` (`No lane selected`), `Off`, `Inactive`.
- **Selecting CUWin Plugin:** Automatically hides official `cua_run_code`/`cua` tools and the ~16.5 KB official prompt without editing official config, and exposes separate **Desktop control** and **Browser control** sub-switches. Turning off both sub-switches keeps the menu open so you can turn either control back on directly.
- **Switching to DSH Official:** Pauses and hides all Computer Use Win tools, prompts, task note recall, and plugin-only quick actions while remembering your previous selection across reloads and restarts (without ever re-enabling globally disabled controls). If official Computer Use is disabled in DSH, the switch displays **Inactive** explicitly instead of falling back to the plugin.
- **`WCU_ENGINE_BUSY` scope:** Only blocks overlapping cross-engine tool calls within the same chat session while a tool call from the previous engine is still running; it does not lock the whole turn or prevent clicking the engine switch.
- **Chat preset note:** DSH `0.3.0`'s (`0.3.0-rc.3`–`0.3.0-rc.5`) built-in **Chat** preset allows web search only—switch to a standard or agent mode for Computer Use.

Other options:

- **New chat → Always off:** chats created afterwards that have no choice of their own start without computer use until you turn it on; earlier chats are unaffected.
- **Show control button in chat** off (or clicking **Hide composer button…**): hides the composer button across all chats without changing permissions or engine selection; turning **Show control button in chat** back on restores the button and keeps previous per-chat choices.
- A capability turned off globally cannot be turned on in a chat.

### Permanent `/wincu` local commands

Starting in `v0.7.0`, `/wincu` stays permanently registered regardless of whether **Show control button in chat** is on. Six local operations commands execute directly in the plugin and consume **zero model tokens**:

| Command | Alias | What it does |
|---|---|---|
| `/wincu status` | — | Show this chat's control state, selected engine, and idle hibernation state |
| `/wincu doctor` | — | Run the 4-layer **Connection diagnostics** check immediately |
| `/wincu pause` | — | Pause active automation and start human handoff |
| `/wincu resume` | — | Tell DSH you finished the manual step (verifies read-only first) |
| `/wincu workflows` | `/wincu wf` | List saved local workflows |
| `/wincu save-workflow` | `/wincu save-wf` | Create a workflow draft from the current turn |

When **Show control button in chat** is on, per-chat toggle commands also work:

```text
/wincu on
/wincu off
/wincu toggle
/wincu desktop off
/wincu browser on
/wincu engine official
```

### Quick Command Palette (`Ctrl+Shift+K`)

Press **`Ctrl+Shift+K`** (IME-safe) anywhere in DSH Settings or the plugin UI to open the Quick Command Palette and filter commands or workflows:

- Run **Connection diagnostics**
- Pause / resume automation
- Export the latest offline HTML turn report
- Jump to **View notes and workflows** or quick-launch a saved workflow

## Multi-chat concurrency: browser tabs vs. desktop lock

- **Browser tab concurrency across chats:** Separate chats working on **different** browser tabs interleave automatically via per-RPC turn ownership switching. If another chat has an in-flight browser RPC, incoming calls queue for up to **15 seconds**; only two chats targeting the **same tab** return `COMPUTER_USE_BUSY` immediately.
- **Desktop exclusivity and early wake-up:** Only one chat can drive the desktop mouse and foreground windows at a time; another chat trying to use the desktop receives `COMPUTER_USE_BUSY`. A waiting chat calling passive `wait` wakes up early as soon as the lock releases, and hardware `Esc` wakes and cancels queued calls immediately.

## Related pages

[Settings Guide](Settings-Guide) · [Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Workflows and Learning](Workflows-and-Learning) · [Safety and Privacy](Safety-and-Privacy) · [Error Codes](Error-Codes)
