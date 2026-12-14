[简体中文](使用指南) | **English**

How DSH carries out a computer-use task, what appears on screen while it works, and how to phrase tasks so they succeed.

## How a task runs

Each step follows a Look → Locate → Act → Confirm loop:

| Stage | What DSH does |
|---|---|
| Look | Lists windows and tabs, reads the control tree (Windows UI Automation) or a page outline, or uses OCR and screenshots |
| Locate | Finds the button, input box or page element to use |
| Act | Works on controls or the page directly in the background first, and briefly borrows the mouse and keyboard only when needed |
| Confirm | Waits for the expected change, then checks the result |

Clicks and typing usually only report "sent" (`verification: "sent"`): the input was delivered, which does not mean the goal was reached. Only when `wait_for` sees the expected window, control or text does a result report "observed" (`verification: "observed"`). So say **what counts as done** when you give a task, and DSH will check it.

## Tips for giving tasks

1. **State the goal and how to tell it is done.** "…then confirm that 'Settings saved' appears" is more reliable than "…then click Save".
2. **Name the window, app or site.** For example "in the open Calculator" or "open github.com in the connected Edge".
3. **Leave web tasks to the browser lane.** With the [browser extension](Browser-Use#browser-extension-recommended) installed, web tasks run in your own browser with your existing sign-ins; actions inside the page do not move the mouse or take the foreground.
4. **Type passwords and verification codes yourself.** When a sign-in is needed, DSH asks you to sign in in the browser yourself.
5. **Spell out steps that send, buy or delete.** The plugin tells DSH to ask you before such actions, but the model is what follows that rule: the plugin cannot tell from the arguments whether an ordinary page button sends a message or makes a payment. See [Safety and Privacy](Safety-and-Privacy).
6. **Save repeated procedures.** After a run works, ask DSH to save it as a [saved workflow](Workflows-and-Learning) and replay it by name later. When a task went smoothly, say "learn this".
7. **Pick the right work mode.** The default, Low disruption, works in the background so you can keep using the PC; for full isolation, use a [virtual machine](Work-Modes-and-VMs).

### Example prompts

Desktop apps:

> Type "Meeting notes" in Notepad, then read the text back to confirm it was written.

> In the open Calculator, compute 25 × 4 and read the result.

Web:

> Open the browser, search for "Windows UI Automation", confirm that results appear, and summarize the key points.

> In the connected Edge, open the GitHub notifications page and list the titles of unread notifications. Do not click any button.

Saved workflows:

> Save the steps you just did (fill in the city, click Save and check for "Settings saved") as a workflow named "Save settings".

> Run the workflow "Save settings", this time with the city Harbin.

## What you see while it works

| Element | What it is | Where to set it |
|---|---|---|
| Task list | Shows this turn's tasks and the current step at the bottom of the chat. **Plan** (default) has DSH list the main tasks before its first action; **Auto** groups consecutive actions of the same kind, with no extra model output. | Takeover cues and stopping → Task list |
| Progress overlay | A semi-transparent window in a screen corner that shows DSH's reasoning and replies step by step, and stays 20 seconds after the turn ends. Locked by default, so clicks pass through. | Takeover cues and stopping → Progress overlay |
| Takeover cues | Appear the first time a turn uses the real mouse or keyboard: a glow on the screen edges, a banner and the DSH pointer. Web-only work, reading the screen and background actions do not show them. | Takeover cues and stopping |
| Shrink DSH | Only in Foreground mode: the DSH main window shrinks to the top-right corner and is restored when the turn ends. | Takeover cues and stopping → Shrink DSH |
| Blue-framed browser | The DSH browser has a blue window frame; the tab DSH is working in shows a blue arrow icon; a small glowing arrow on the page marks where DSH clicks. | Web and browser |
| "DSH" tab group | When DSH works through the browser extension, tabs it opens for a task go into a blue "DSH" tab group. | Web and browser → Your browser |

![The live task list at the bottom of the chat](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-task-list-en.png)

### Progress overlay

![Progress overlay while running and when finished](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-progress-overlay-hd-en.png)

- **Move and resize**: rest the pointer on the lock icon at the top right for about 0.4 seconds to unlock the overlay for a moment, then drag the title to move it, drag an edge to resize, or scroll the text. It locks again about 1.5 seconds after the pointer leaves. You can also click **Adjust overlay** in Settings for a 60-second adjustment preview.
- **Content**: **Source** (default) shows the existing output step by step with no extra tokens; **AI summary** uses the chat's model to sum up progress in a sentence or two, which costs extra tokens.
- **It shows only the chat currently using computer use.** When the model gives no reasoning text, it shows only the status.

## After the turn

When the turn ends, the task list folds into a **step summary**: expand it to check each step, click **View screenshot** to open local screenshots, and read the final answer. Screenshots come back as local PNG files rather than base64 in the chat context.

![Step summary, screenshots and the final answer](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-search-steps-hd-en.png)

## Stopping

| How | When it works |
|---|---|
| **Esc** or the extra stop key | After the turn has used the real mouse or keyboard (while the takeover cues show). It still works with the banner turned off. |
| DSH's **Stop** button | Any time, including web work, reading the screen and background actions. |
| Corner failsafe | Rest the mouse in the top-left corner of the screen for 500 ms and further foreground physical input is refused; move away to resume. |
| **Stop** in the extension menu, or **Cancel** on the browser's debugging bar | When DSH works in your own browser through the extension. |

A turn stopped with Esc is not retried automatically, and queued messages are kept. It resumes by itself when you start the next task or send "continue"; there is nothing to reset in Settings. Record an extra stop key with **Add key** next to **Esc to stop** on the **Takeover cues and stopping** card, for example F8 or Ctrl+Alt+K.

## Per-chat control

After you set **Main switches → Chat switch** to **Default on** or **Default off**, a switch appears beside the input box. It turns both on or off together, or you can open its menu to switch desktop and browser control separately. You can also type in the chat:

```text
/wincu desktop off
/wincu browser on
```

- With **Default off**, chats created afterwards that have no choice of their own start without computer use; click the switch to turn it on. Chats that existed before are not affected.
- With **Hidden** (the default), every chat follows the global settings and `/wincu` is not registered.
- A capability turned off globally cannot be turned on in a chat.

## Only one chat can use the desktop at a time

While another chat is using the desktop, new calls return `COMPUTER_USE_BUSY`. Wait for that turn to end, or stop it first, then try again.

## Related pages

[Settings Guide](Settings-Guide) · [Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Safety and Privacy](Safety-and-Privacy)
