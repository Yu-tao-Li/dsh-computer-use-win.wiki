[简体中文](固定工作流与自我学习) | **English**

Repeatable browser, desktop, or cross-lane procedures can be saved as **workflows** and replayed with one sentence or one click. Common read-only public-site lookups are covered out of the box by built-in **site recipes**. **Task notes** save short local notes per app or site for future turns. Updated for `v0.7.3`; everything stays on this PC (isolated per `WCU_HARNESS_ID` in standalone MCP clients).

## Saved workflows (`v0.7.0` / `version: 2`)

`v0.7.0` expands workflows to `version: 2` across three kinds while keeping `version: 1` assertion-driven workflows (1–20 steps) fully backward-compatible:

| Workflow kind | Scope | Notes |
|---|---|---|
| `browser_workflow` | Web tasks | Multi-tier semantic locators, controlled read-only navigation self-healing, parameterized replay (up to 100 steps) |
| `desktop_workflow` | Windows desktop apps | Replays desktop UI steps using multi-anchor `UiaSelectorBundle` locators |
| `mixed_workflow` | Browser ↔ desktop hybrid | Links verified browser downloads via `$artifact:download_N` across desktop processing and upload steps |

### Way 1: One-click "Create workflow draft" and saving from chat

After a successful browser, desktop, or hybrid turn, you can turn the steps directly into a workflow draft:

- **Turn summary button or local command**: click **Create workflow draft** on the turn summary row, or enter the zero-token local command `/wincu save-workflow` (alias `/wincu save-wf`).
- **Zero plaintext inputs and automatic download linking**: draft generation reads only the session-isolated, redacted turn record, strips typed values and single-character keys into neutral parameter slots (`field_1`, `field_2`, …), filters failed retries and read-only observation noise, and collapses sensitive segments into `manual_barrier` steps (never appending automatic `Enter`). For hybrid turns, verified downloads are backfilled into `turn-trace.jsonl` automatically so `$artifact:download_1` links through with no manual editing.
- **Review before saving**: the result lands in **Pending drafts** with write steps highlighted in red; review and confirm its name, steps, and parameters, then click **Save workflow** to store it as a saved workflow.

You can also still save a single-window `version: 1` workflow (up to 20 steps) directly in chat after seeing the success message:

> Save the steps you just did (fill in the city, click Save and check for "Settings saved") as a workflow named "Save settings".

Later, in a new chat (or pick it from `/wincu workflows` / `/wincu wf`):

> Run the workflow "Save settings", this time with the city Harbin.

### Way 2: Demo recording in the browser

You can also demonstrate a web procedure yourself and record it as a v2 workflow draft:

1. Choose one of two recording entry points:
   - **Extension side panel "Demo recording" tab (recommended, Edge / Chrome extension `0.2.0`)**: open the **Computer Use Win Browser Connector** side panel in Edge or Chrome → **Demo recording** (labeled **Recording** in published `0.2.0` store builds) to start and stop controlled single-tab recording directly from the trusted extension UI (Edge and Chrome `0.2.0` are both live on their stores; older `0.1.2` installs still support recording via host confirmation + popup tab consent; `0.1.1` returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`; untrusted MCP calls targeting extension tabs stay blocked with `WCU_POLICY_DENIED`). Note: the Firefox 142+ MV3 add-on `0.2.0` added in `v0.7.1` does not include **Demo recording** (its 3-tab sidebar provides **Live Tasks / Library / Access & Diagnostics**); on Firefox, use Way 1 (**Create workflow draft**) or visible dedicated DSH browser recording instead.
   - **Dedicated DSH browser (visible window)**: requires **Show dedicated browser window** on (headless returns `WORKFLOW_RECORDING_REQUIRES_VISIBLE_BROWSER`) plus non-skippable host confirmation.
2. Perform the steps on the page yourself. While recording with the extension, the icon shows a red `REC` badge and all AI-automated input is blocked (`RECORDING_INPUT_BLOCKED`). Recording captures structural locators and step types only — it **never reads, records, or saves typed plaintext, passwords, OTPs, payment values, screenshots, or page content**.
3. Stop recording when finished. Recording also stops automatically on cross-origin navigation, closing the tab, or reaching 15 minutes. Each recording holds up to 100 steps on a single tab and does not record actions inside iframes.
4. Recorded steps are stored first as an unconfirmed local **workflow draft** (`test-cases/drafts/`) and are never auto-saved or auto-run.

### Way 3: Import Chrome DevTools Recorder JSON (`import_devtools`)

If you already have a JSON export from Chrome DevTools Recorder, import it safely as a workflow draft in either way:

- **From Settings**: open **Settings → Computer Use → Advanced → View notes and workflows → Workflows & recipes** to preview and import; or
- **Local CLI**: run `node scripts/workflow-local.mjs import <file.json>` in the plugin folder to mint a single-use, TTL- and profile-bound `importRef`, then pass it to `batch.testCase` with `operation: "import_devtools"`.

The importer strictly validates structure (up to 100 steps; rejects iframes, non-main targets, `waitForExpression`, and non-Enter or modifier keystrokes), discards raw `step.value` into neutral parameter slots, and marks clicks and `Enter` as `risky: true`. The raw JSON and file path never pass through the model.

### Multi-strategy locators, controlled self-healing, and replay safeguards

- **7-tier `SelectorBundle` / `UiaSelectorBundle`**: stores up to **6 scored candidates per step** across 7 stability tiers (`testAttr` / `aria` / `id` / `pierce` / `css` / `xpath` / `text` on web, down-weighting dynamic IDs and hashed classes, plus multi-anchor UIA locators on desktop), with bounded SPA hydration waits and same-origin iframe / open Shadow DOM support.
- **Controlled self-healing (read-only navigation steps only)**:
  - Enabled **only on read-only navigation steps**, using 6-gate same-origin unique matching and capped at **3 heals per run**.
  - **Write and risky steps strictly forbid self-healing**: on page drift or locator ambiguity, replay halts immediately and marks the workflow **Needs recheck** (`needsRecheck`) rather than guessing.
- **Runtime `$artifact:download_N` binding**: maps verified downloads dynamically per run instance, producer step, and originating tab; missing files fail with `WORKFLOW_ARTIFACT_MISSING` and multi-tab matches fail closed with `WORKFLOW_ARTIFACT_AMBIGUOUS`.
- **Unconfirmed step gate (`WORKFLOW_STEP_UNCONFIRMED`)**: if a write step or assertion cannot confirm its outcome, dependent steps pause immediately to prevent cascading errors.
- **Manual barriers (`WORKFLOW_MANUAL_BARRIER`)**: password fields, one-time codes, payment cards, CAPTCHAs, or live sensitive fields always halt replay for manual human completion.
- **High-risk and local-browser approvals**: submit, pay, order, send, delete, confirm, publish, form submits, and `Enter` are flagged `risky: true` and require single-use `policy.mjs` confirmation (with CaMeL cross-origin taint checks); replaying in your local Edge / Chrome / Firefox 142+ via the extension always asks for approval and cannot be skipped.
- **Drift and duplicate-submit guards**: origin or path-segment mismatch halts with `WORKFLOW_PAGE_DRIFT`; missing or ambiguous elements halt with `WORKFLOW_TARGET_NOT_FOUND`; an already-visible success checkpoint stops safely (`checkpointAlreadyPresent`) without submitting again.

## View notes and workflows: workflows, site recipes, and task notes

Under **Settings → Computer Use → Advanced**, click **View notes and workflows** (also reachable via the `Ctrl+Shift+K` command palette or `/wincu workflows`). It contains two tabs:

### Tab 1: Workflows & recipes

- **Saved workflows and pending drafts**: inspect and edit steps, review risk-highlighted write steps, promote drafts into saved v2 workflows via **Save workflow**, edit **Keywords**, enable/disable, use **Mark checked** on **Needs recheck** workflows, or delete (two-step confirmation).
- **Import and export**: preview and import Chrome DevTools Recorder JSON or portable DSH workflow bundles, and export saved workflows.
- **Drift re-anchoring (`workflow-repin`)**: when a web page or desktop UI changes, inspect **Page element changes to review** and apply single-step (**Update target**) or batch (**Apply all N fixes**) locator updates instead of re-recording from scratch.
- **Parameterized run**: fill parameters in the workflow run modal and click **Send to chat to run** to launch directly in chat (automatically copies a safe run prompt if direct send is unavailable).
- **Declarative local site recipes**:
  - Pure declarative JSON recipes (zero scripts, zero symlinks/junctions) that strictly enforce exact origins, path-segment boundaries (so `/catalog` never matches `/catalogue`), and enabled subtools, with same-origin warm read-only tab reuse and per-site `minIntervalMs` throttling.
  - Ships with **7 built-in read-only public-site recipes** (no sign-in required; recalled even on cold start before any workflows or notes exist): **GitHub** (`github-repo-meta`), **arXiv** (`arxiv-paper-meta`), **Wikipedia** (`wikipedia-summary`), **PyPI** (`pypi-package-meta`), **npm** (`npm-package-meta`), **MDN Web Docs** (`mdn-web-docs`), and **Hugging Face** (`huggingface-models`).
  - Actions: **Preview**, **Check recipe** (shown inside cards as **Check setup** — static validation of steps and URLs without running the recipe), **Customize locally** (`eject` into local `overrides/`), and **Reset** (`reset`).

### Tab 2: Task notes

- Lists task notes grouped by desktop app (executable name) or site domain, showing origin (**User** vs. **Auto**), usage stats (**Shown in N runs, M completed**), enable/disable toggle, and two-step delete.
- **Auto-disable and drift review**: a note shown across **3 consecutive failing turns** is disabled automatically (a user stop counts against it without turning it off); when an app version drifts or consecutive failures happen, notes are flagged **Needs review** so you can verify or remove outdated advice.
- With **Automatic** task notes, click **Review now** to run an immediate review (or after the next task if no task has run since startup).

## Task notes and memory firewall

Choose under **Settings → Computer Use → Advanced → Task notes**:

| Mode | What it does |
|---|---|
| **On request** (default) | Records only when you ask — either beforehand ("remember what comes next") or afterwards ("learn this" / "remember how you did it"). After-the-fact recording reads only the current session's **in-memory redacted turn traces** (never written to disk, 15-minute TTL). |
| **Automatic** | At the end of each task, appends redacted control/action records locally (`calls.jsonl` — zero typed text, passwords, page content, or screenshots) and periodically asks the chat's model to turn them into short notes at your chosen **Review frequency**. |
| **Off** | Records no new notes and sends no saved notes to the model. Saved and enabled workflows and built-in site recipes can still be recalled and run on request. |

### Recall and review frequency

- The first time a new chat observes an app or site, up to **3** active notes are attached (user-requested notes first, then ordered by turn success rate).
- **Review frequency** applies only to **Automatic** task notes: **Daily**, **Weekly** (default), or **Every 20 tasks**. Daily and weekly reviews require at least 5 tasks (the first review does not wait a full period). Reviews run at the selected interval when new records exist; each review makes one model request, and if a review does not finish you can try again later (automatic reviews back off for one hour after a failure).
- Changing **Task notes** restarts the plugin's tool service (because tool descriptions change); changing **Review frequency** does not.

### Persistent memory firewall (`WCU_MEMORY_WRITE_APPROVAL`)

Starting in `v0.7.0`, even under Full Access, if the current session is tainted by **page data (not instructions)** or external desktop OCR (CaMeL taint), calling `experience.save` or `testCase.save` triggers **`WCU_MEMORY_WRITE_APPROVAL`** and requires your explicit approval before persisting any note or workflow, preventing prompt-injection memory poisoning.

### Storage folders

Workflows and drafts live in `test-cases` (`WCU_TEST_CASE_DIR`), local/override recipes in `recipes` (`WCU_RECIPES_DIR`), and task notes in `experience` (`WCU_EXPERIENCE_DIR`) inside the plugin data folder; see [Installation and Updates](Installation-and-Updates#plugin-data-folder).

## Historical upgrade note (0.6.10 → 0.6.11+)

If you are upgrading directly from `0.6.10` or earlier to `0.6.11+` (including `v0.7.0`–`v0.7.3`), note that `0.6.11` rewrote the concurrency lock of the note store. To avoid old and new locks writing note files at the same time:

1. Before upgrading, **fully quit the old DSH Desktop** (right-click the tray icon → Quit) and make sure no `server.mjs` process remains.
2. The note store requires a local file system that supports hard links (for example, a local NTFS drive).
3. If you keep seeing `EXPERIENCE_BUSY`, verify no other program is accessing the note folder and back up the files. **Do not delete lock files by hand**; the plugin does not force-remove locks of unknown origin either.

## Related pages

[Browser Use](Browser-Use) · [Safety and Privacy](Safety-and-Privacy) · [Settings Guide](Settings-Guide#advanced) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Error Codes](Error-Codes#workflows-and-task-notes)
