[简体中文](反馈问题指南) | **English**

A good report helps the maintainer reproduce and fix a problem faster. This page explains how to export the diagnostics file, what to put in a report, and where to send it.

## Check first

- You have [fully quit and reopened DSH](Troubleshooting#do-these-three-things-first), and the problem is still there.
- You are on the latest version. Click **Check for updates** in **Settings → Computer Use**, or see [Releases and Compatibility](Releases-and-Compatibility).
- You searched the [FAQ](FAQ), [Troubleshooting](Troubleshooting) and [existing issues](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues?q=is%3Aissue) for the same problem. If an issue already exists, add your environment and diagnostics there.

## Export the diagnostics file

1. Do it right after the problem happens if you can; don't restart DSH first.
2. Open **Settings → Computer Use** and click **Report a problem** to the right of the title.
3. The plugin saves a TXT to your Downloads folder, selects it in File Explorer, and asks your default browser to open GitHub's new-issue page. If the Downloads folder can't be written, Windows asks you where to save the diagnostics file.

### What's in the diagnostics file

| Content | Notes |
|---|---|
| Environment | Windows, DSH and plugin versions and so on |
| Related settings | The Computer Use setting values |
| Self-check | The plugin's self-check results |
| The last 30 tool calls | Typed text keeps only its length |
| Up to 200 lines of plugin log | Entries that cannot be reliably redacted are left out |
| Summaries of DSH's last 3 crash reports | Only the source, stage, version, the first lines of the error, and lines that mention this plugin |

Console output from DSH's renderer process is never included. Screenshots are not attached automatically; add them yourself if needed.

> **Note**: The diagnostics file is redacted as far as possible, but **open and check it yourself before uploading** to make sure it has no window titles, URLs, file paths or account details you don't want to make public. Issues are public.

## Write a good report

### Title

Describe the symptom in one sentence, for example "Characters are dropped when typing Chinese into Notepad in Low disruption mode", rather than "It doesn't work".

### Body template

Copy the template below, fill it in and submit:

```markdown
## Environment
- Windows version: (e.g. Windows 11 Pro 24H2)
- DSH version: (e.g. DSH Desktop 0.2.2)
- Plugin version: (e.g. 0.6.11)
- Work mode: Low disruption / Foreground / Virtual machine (connection)
- Browser (required for web problems): browser name and version, extension version or DSH browser

## What happened
(What happened, with the exact error message or code)

## Steps to reproduce
1.
2.
3.

## Expected result
(What should have happened)

## Attachments
- Diagnostics TXT (checked)
- Screenshots or a recording (optional)
```

### Tips

- **Include the error code**: the upper-case code at the start of an error (such as `BROWSER_PROFILE_IN_USE`) is the most useful part; you can look it up in [Error Codes](Error-Codes) first.
- **Name the app or site**: the same action can behave very differently in different apps.
- **Write steps if you can reproduce it**: ideally, steps anyone can follow to see the same problem.
- **One problem per issue**.

## Where to send it

| Kind | Where |
|---|---|
| Bugs, crashes, unexpected behavior | [Open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new) |
| Feature ideas | [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas) |
| Questions | [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a) |
| Sharing how you use it | [Show and tell discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/show-and-tell) |
| The experimental remote Windows (WinRM) connection | [#101](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/101) |

**Don't** post passwords, tokens, private page content or screenshots with private information in public issues or discussions.

## Related pages

[Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes) · [Contributing](Contributing)
