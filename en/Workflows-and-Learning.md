[简体中文](固定工作流与自我学习) | **English**

Procedures you repeat often can be saved as **workflows** and replayed with one sentence. DSH can also write down what worked (**Learning**) and use it the next time it meets the same app or site. Both are stored on this PC.

## Saved workflows

### Save a run that worked

After running the procedure through in one window and seeing the success message, tell DSH:

> Save the steps you just did (fill in the city, click Save and check for "Settings saved") as a workflow named "Save settings".

Later, in a new chat:

> Run the workflow "Save settings", this time with the city Harbin.

DSH replays it by the meaning of the controls rather than by copying coordinates. Such a workflow has up to 20 steps and works for both desktop apps and web pages.

### Record it in the browser (0.6.9+)

You can also demonstrate a web procedure yourself and let DSH record it:

1. Open the page to record in either:
   - the **DSH browser** with **Show window** on (headless cannot record and returns `WORKFLOW_RECORDING_REQUIRES_VISIBLE_BROWSER`); or
   - Chrome or Edge with **Browser Connector 0.1.2** installed (0.1.1 returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`).
2. Ask DSH to start recording. DSH asks for your approval; with the extension, you also agree to record that tab in the extension popup.
3. Go through the steps on the page yourself. When recording with the extension, the extension icon shows a red `REC` badge, and DSH cannot act in that tab meanwhile; it only records your actions.
4. When you are done, ask DSH to stop recording, or click **Stop recording** in the extension menu. Recording also stops by itself when you move to another site, close the tab, or reach 15 minutes.
5. The recording is first kept as a **draft**; it is not saved or run by itself. DSH saves it as a workflow only after you confirm its name and steps.

A recorded workflow has up to 100 steps, covers a single tab, does not record actions inside iframes, and keeps no screenshots or page content.

**Advanced**: if you already have a JSON export from the Chrome DevTools Recorder, run `node scripts/workflow-local.mjs import <file.json>` in the plugin folder to get a one-time reference, then give it to DSH to import as a draft. The original JSON and the file path never pass through the model.

### Safeguards when replaying

- **Steps that change data need your approval**: in recorded web workflows, buttons that submit, pay, order, send, delete, confirm or publish, as well as form submits and Enter, are marked high-risk, and DSH asks you to confirm before running.
- **Replays in your own browser always ask first**: replaying in your personal browser through the extension needs approval every time; it cannot be skipped.
- **You always type passwords and codes**: at a password, one-time code, bank card field or CAPTCHA, the workflow stops (`WORKFLOW_MANUAL_BARRIER`) for you to finish by hand.
- **It stops when the page changed**: if the site or path differs from the recording, it stops (`WORKFLOW_PAGE_DRIFT`); if no unique target element is found, it does not click at random (`WORKFLOW_TARGET_NOT_FOUND`) and marks the workflow **Needs recheck**.
- **No repeats after success**: if the success message is already showing before an action, DSH stops safely instead of submitting again.

### Managing workflows

Under **Settings → Computer Use → Advanced**:

- The **Workflows** row lets you copy example prompts.
- Click **View** to manage notes and workflows in one place: edit trigger keywords, enable or disable, use **Mark checked** on a workflow that **Needs recheck**, or delete (asks twice).

Workflows and drafts are stored in the `test-cases` folder of the plugin data folder, see [Installation and Updates](Installation-and-Updates#plugin-data-folder).

## Learning

Choose under **Settings → Computer Use → Advanced → Learning**:

| Mode | What it does |
|---|---|
| **If asked** (default) | Learns only when you ask. Say "remember what comes next" beforehand, or "learn this" / "remember how you did it" afterwards. Learning afterwards only looks back at this chat's redacted action record in memory and writes nothing to disk. |
| **Auto** | At the end of each task, records on this PC which controls and actions were used, and periodically has the chat's model turn them into notes. It does not record typed text, passwords, page content or screenshots. |
| **Off** | Records no new notes and gives existing notes to the model no more. Saved and enabled workflows can still be recalled and run on request. |

### How notes are used

- Notes are kept per app name or site domain, and are short.
- The first time a new chat uses an app or site, DSH brings in up to 3 related notes.
- A note that fails 3 tasks in a row is disabled automatically.

### Review frequency

Only changeable with **Auto** learning: **Daily**, **Weekly** (default) or **Every 20** tasks.

- Daily and weekly reviews also wait for at least 5 tasks; the first review does not wait a full period.
- Each review is one model request and costs tokens. After a failure, it does not retry within an hour.
- Click **Review now** in **View** to review right away.

Changing the **Learning** mode restarts the plugin's tool service (the tool descriptions change with it); changing **Review** does not. Notes are stored in the `experience` folder of the plugin data folder.

## Upgrading to 0.6.11

0.6.11 rewrote the concurrency lock of the note store. To keep the old and new locks from writing the note files at the same time:

1. Before upgrading, **fully quit the old DSH Desktop** (right-click the tray icon → Quit) and make sure no `server.mjs` process is left.
2. The note store needs a local file system that supports hard links (for example, an NTFS drive on this PC).
3. If you keep getting `EXPERIENCE_BUSY`, first make sure no other program is using the note folder, and back up the files. **Do not delete the lock files by hand**; the plugin does not force-remove locks of unknown origin either.

## Related pages

[Browser Use](Browser-Use) · [Safety and Privacy](Safety-and-Privacy) · [Settings Guide](Settings-Guide#advanced) · [Error Codes](Error-Codes#workflows-and-learning)
