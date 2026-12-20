[简体中文](反馈问题指南) | **English**

Clear diagnostics and reproduction steps help the maintainer pinpoint and fix problems faster. This page covers the diagnostic tools available in **Computer Use Win** (`v0.7.1`), the issue template, privacy checks before posting, and where to submit feedback.

## Check first

- You checked **Service status → Show details** in Settings or ran `/wincu doctor` (**Connection diagnostics**), and fully quit and reopened DeepSeek Harness (DSH) (see [Troubleshooting](Troubleshooting); for standalone clients, run `wcu-settings doctor` for **Environment check** and restart your client), and the problem persists.
- You are on the latest version (`v0.7.1`). When an update is available, click the soft-blue **Update** button in the **Settings → Computer Use** title bar (opening the equal-width **Enable Auto-update** / **Update now** menu), click **Check for updates**, or run `npm install -g dsh-computer-use-win@latest`; see [Releases and Compatibility](Releases-and-Compatibility).
- You searched the [FAQ](FAQ), [Troubleshooting](Troubleshooting), and [existing issues](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue). If a matching issue exists, add your environment and redacted diagnostics as a comment there.

## Diagnostic tools

Capture diagnostics right after the problem occurs if possible—before restarting DSH or your client.

### 1. Copy summary (fast redacted snippet)

Click **Show details** on the top **Service status** bar in **Settings → Computer Use** (or open **Connection diagnostics** via `/wincu doctor`, or use a completed **turn summary** row) and click **Copy summary** to copy a compact redacted block ready to paste into a GitHub Issue or comment.

- Automatically redacts Windows account SIDs (`S-1-5-21-*` and `S-1-12-1-*`) to **`<sid>`** (`#180`) and excludes typed plaintext.
- From `v0.7.1`, **Service status → Show details → Local extension connection** (and **Connection diagnostics** Layer 2) retains boolean elevation status and surfaces redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED` without exposing account names or SIDs (`#187`, `#188`).
- Best for quick connection reports, error codes, and follow-up comments.

### 2. Export full diagnostics TXT (`Report a problem`)

For complex bugs, crashes, or bridge issues, export the full diagnostics TXT:

1. Open **Settings → Computer Use** and click **Report a problem** to the right of the title.
2. The plugin saves a TXT file to your Downloads folder, selects it in File Explorer, and asks your default browser to open GitHub's new-issue page. If Downloads cannot be written, Windows prompts you to choose another location.

| Content | Notes |
|---|---|
| Environment | Windows, DSH, and plugin versions, engine state, etc. |
| Related settings | Computer Use setting values |
| Self-check | Plugin self-check and Connection diagnostics results |
| The last 30 tool calls | Typed text keeps only its length, never plaintext |
| Up to 200 lines of plugin log | Entries that cannot be reliably redacted are omitted |
| Summaries of DSH's last 3 crash reports | Only the source, stage, version, opening error lines, and lines mentioning this plugin |

Console output from DSH's renderer process is never included. Screenshots are not attached automatically; redact and attach them manually if helpful.

### 3. Export Replay Report (offline HTML)

For multi-step web/desktop drift or cross-lane issues, click **Export Replay Report** on a completed **turn summary** row (or open the `Ctrl+Shift+K` command palette to export the latest report). This produces a **single-file, offline self-contained HTML turn replay report** containing the step timeline and metadata for offline review or issue attachment.

### 4. Standalone AI client environment check (`wcu-settings doctor`)

When running **Computer Use Win** outside **DeepSeek Harness** (such as Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, or Qoder), run in PowerShell:

```powershell
wcu-settings doctor
```

You can also click **Copy diagnostics** under **Environment check** in `wcu-settings web`. If you use the multi-harness setup CLI, run `wcu-install doctor` to check client configuration and include the redacted output together with your client ID (`WCU_HARNESS_ID`) and Node.js version.

> **Privacy check before posting**: Diagnostics TXT files, copied summaries, and offline HTML Replay Reports are redacted where possible, but **always inspect them yourself before uploading**. **Never** paste unredacted passwords, cookies, private tokens, sensitive URLs, private paths, or screenshots containing private data into public Issues or Discussions.

## Write a good report

### Title

State the concrete symptom in one sentence, for example "Extension `0.2.0` stays in Connection locked (`USER_CANCELED_LOCKED`) state after clicking Cancel on the Edge debugging bar", rather than "It doesn't work".

### Body template

Copy, fill in, and submit:

```markdown
## Environment
- Windows version: (e.g. Windows 11 Pro 24H2)
- Client / Host version: (e.g. DeepSeek Harness Desktop 0.3.0-rc.3 / Antigravity / OpenClaw / Cursor)
- Computer Use Win version: (e.g. 0.7.1)
- Engine & desktop mode: CUWin Plugin / DSH Official; Low disruption / Foreground / Virtual machine (connection)
- Browser (required for web issues): browser name & version, Computer Use Win Browser Connector version (Edge/Chrome 0.1.2 / 0.2.0, Firefox 142+ 0.2.0 `computer-use-win@computeruse.win` from AMO / signed `.xpi` or temporary `about:debugging`) or dedicated DSH browser

## What happened
(Describe what occurred, including the exact error message or upper-case error code)

## Steps to reproduce
1.
2.
3.

## Expected result
(What should have happened)

## Diagnostics & attachments
- Copy summary / `wcu-settings doctor` output (reviewed)
- Diagnostics TXT or offline Export Replay Report HTML (reviewed, optional)
- Redacted screenshots or recording (optional)
```

### Tips

- **Include the error code**: the upper-case code at the start of an error (such as `PIPE_ACCESS_DENIED`, `WCU_ENGINE_BUSY`, `EXTENSION_UPGRADE_REQUIRED`, or `storage_untrusted`) is the fastest clue; check [Error Codes](Error-Codes) first.
- **Name the app or site**: desktop UI frameworks and web editors behave very differently.
- **Provide reproducible steps**, and keep **one problem per issue**.

## Where to send it

| Kind | Where |
|---|---|
| Bugs, crashes, unexpected behavior | [Open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new) |
| Feature ideas | [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas) |
| Questions | [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) |
| Sharing how you use it | [Show and tell discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/show-and-tell) |
| Experimental remote Windows (WinRM) | [#101](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/101) |

## Related pages

[Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) · [Contributing](Contributing)
