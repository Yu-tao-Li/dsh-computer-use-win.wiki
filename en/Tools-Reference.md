[简体中文](工具参考) | **English**

**Computer Use Win** (`dsh-computer-use-win` `v0.7.3`) provides **26 MCP tools**: 25 action tools plus 1 management tool, `tools`, keeping tool counts and names backward-compatible. This page is an overview; `tools/list` returned by the server is authoritative for each tool's full schema and bounds, see the repository document [MCP tools](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/docs/wiki/mcp-tools.md).

On **DeepSeek Harness** (DSH) `0.3.0-rc.3`–`0.3.0-rc.5`, each chat chooses either **CUWin Plugin** or **DSH Official** (strictly mutually exclusive): selecting **CUWin Plugin** hides official `cua_run_code`/`cua` tools and strips the ~`16.5 KB` official `computer-use:dsh-cua` system prompt section; switching to **DSH Official** hides all plugin tools, prompts, and recall so the two context footprints never stack.

## Naming

- A tool's original name is `windows_computer_use_<name>`, for example `windows_computer_use_click`.
- In DSH, the bridge adds the prefix `mcp__wincu__`, for example `mcp__wincu__windows_computer_use_click`.
- Below, only short names are used, for example `click`.

## Tools at a glance

The **Essentials** column marks the 12 tools in the **Essentials** (`lite`) preset. Tools marked "desktop only" are hidden when **Desktop control** is off.

### Screen and content

| Tool | Settings name | What it does | Essentials |
|---|---|---|---|
| `health` | Check connection | Checks desktop/browser lane status, monitor DPI layout, and failsafe configuration (does not mutate turn plan tracking in `v0.7.3`) | |
| `snapshot` | Screen and controls | Captures image and UI controls together; supports `detailLevel: "outline"`, `focusQuery`, `scope: "web_content"`, `viewMode: "content"` (merging same-origin `<iframe>` body text), `grid: "coords"`, and `#32770` `nativeDialog` | |
| `accessibility_tree` | Read UI controls | Reads window or page control structure; supports `outline`, incremental `treeDeltaBase`, and `viewMode: "content"` same-origin `<iframe>` merging | |
| `find` | Find controls | Finds controls by text or type (automatic OCR fallback when desktop UIA is sparse) | ✓ |
| `element_info` | Inspect a control | Reads properties by `elementId` or coordinate `(x, y)`, including nearby interactive items, cursor kind, and bounded table/Office COM excerpts | |
| `ocr` | Read screen text | Recognizes text and physical screen coordinates, with optional normalized `region` crop (desktop only) | ✓ |
| `screenshot` | Take a screenshot | Captures a window, monitor, desktop, or tab; supports `elementId` + `padding` crops, `clip` + `zoom` (1–4×), `grid: "coords"` coordinate rulers, exact frame-hash `skipIfUnchanged`, and (in `v0.7.3`, `#235`/`#237`) per-monitor HDR DXGI FP16 tone-mapped capture to sRGB | ✓ |

### Mouse and keyboard

| Tool | Settings name | What it does | Essentials |
|---|---|---|---|
| `click` | Click | Clicks a control or screen/viewport coordinate; supports `expectEffect`, `observeAfter`, `expectDialog`, and `modifiers` | ✓ |
| `double_click` | Double-click | Double-clicks a control or screen/viewport coordinate; supports `observeAfter` | |
| `move` | Move pointer | Moves the pointer or hovers over a control/position; supports `observeAfter` | |
| `drag` | Drag | Drags along a coordinate `path` or semantically from `fromElementId` to `toElementId`, with `modifiers` and `observeAfter` | |
| `scroll` | Scroll | Scrolls a page or control; supports `expectEffect` and `observeAfter` | ✓ |
| `type_text` | Type text | Types text at the focused field (supports `$artifact:<id>`, `expectEffect`, `observeAfter`; blocks password fields pre-dispatch) | ✓ |
| `keypress` | Press keys | Sends keys, key chords, or `thenKeys` sequences; supports `holdMs`, `expectEffect`, and `observeAfter` | ✓ |

### Windows and controls

| Tool | Settings name | What it does | Essentials |
|---|---|---|---|
| `list_windows` | List windows | Lists open desktop windows (including hidden desktop entries) and connected browser tabs | ✓ |
| `launch_app` | Launch an app | Starts an app that stays usable after the tool returns; supports hidden desktop, `observeAfter`, and `$artifact:<id>` (desktop only) | ✓ |
| `activate_window` | Activate a window | Brings the target window or tab to the front (restoring minimized windows) | |
| `move_window` | Move a window | Moves, resizes, snaps (`snap`), or changes window state in physical pixels (desktop only) | |
| `close_window` | Close a window | Asks the app to close gracefully (`WM_CLOSE`) or closes a plugin-opened tab | |
| `focus` | Focus a control | Moves keyboard focus to a control | |
| `invoke` | Use a control | Invokes a button, option, expand/collapse, or scroll-into-view in the background; supports `expectEffect` and `observeAfter` | |
| `set_value` | Set a control value | Fills an editable control or dropdown directly (supports `$artifact:<id>`, `expectEffect`, `observeAfter`); opens URLs on `new-tab` | |

### Waiting and tool management

| Tool | Settings name | What it does | Essentials |
|---|---|---|---|
| `wait` | Wait briefly | Waits for a given duration (wakes early if a contended desktop lock releases) | |
| `wait_for` | Wait for a target | Waits for a window, control, text, URL, or browser network state (6 conditions) | ✓ |
| `batch` | Batch actions | Runs sequential or parallel planned steps (`collectObservations`, `scroll_until`, `backtrack`, `bridge_wait_dialog`); also manages `testCase` workflows, `recipe` site recipes, and `experience` notes | ✓ |
| `tools` | Tool reference and management | 12 operations: on-demand tool loading, extension tab borrowing, cross-lane artifacts, and local PDF printing | ✓ |

## Loading presets and context budget

Choose under **Settings → Computer Use → Work mode and tools → Tool loading** (or `wcu-settings` / `WCU_TOOL_MODE` standalone):

| Preset | Loaded at start | Best for |
|---|---|---|
| **All** (default, `full`) | 26 | Chats that use computer use regularly |
| **Essentials** (`lite`) | 12 common tools | Trimming the fixed tool-definition prefix |
| **On demand** (`lazy`) | Only `tools`; the rest load on demand | Chats that rarely use computer use |
| **Custom** | The tools you tick | Exposing only selected capabilities |

- `0.6.4` briefly defaulted to **On demand** (`lazy`). In `0.6.5` benchmarks, On demand took about 30% longer than All for the same task (extra management calls plus prompt-cache invalidation when the tool list changes), so **All** (26 tools) remains the default.
- For chats that rarely need automation, turn control off per chat from the neutral composer button, set **Settings → Computer Use → Main switches → New chat** to **Always off** (default is **Last used**), or pick **Essentials / On demand**. You can also choose **Hide composer button…** from the button menu without changing permissions (restore anytime under **Show control button in chat**).
- Tools you turn off do not appear in `tools/list`, and direct calls return `TOOL_DISABLED_IN_SETTINGS`. The agent cannot re-enable them through `tools`.
- Switching presets keeps your custom ticks, and changes take effect after the current action finishes.

### `v0.7.3` tool-definition size baseline

Measured with `node test/measure-tool-context.mjs --write` (UTF-16 characters, not model tokens; `full` stays at 26 tools, +6 `tools/list` chars and +20 `instructions` chars vs. `v0.7.2`); authoritative data is in [`docs/tool-context-sizes.json`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/docs/tool-context-sizes.json):

| Scenario | Mode | Tools | `tools/list` chars | `instructions` chars |
|---|---|---:|---:|---:|
| All | `full` | 26 | 43,287 | 1,988 |
| Essentials | `lite` | 12 | 24,253 | 1,988 |
| On demand | `lazy` | 1 | 1,785 | 2,186 |
| Browser control only | `browserOnly` | 23 | 31,944 | 1,339 |
| Browser control only + On demand | `browserOnlyLazy` | 1 | 1,493 | 1,533 |
| Desktop control only | `desktopOnly` | 26 | 38,651 | 1,155 |
| Both off | `disabled` | 1 | 666 | 0 |

- **DSH `0.3.0-rc.3`–`0.3.0-rc.5` mutual-exclusion savings**: selecting **CUWin Plugin** hides official `cua_run_code`/`cua` tools and strips ~`16.5 KB` of the official `computer-use:dsh-cua` system prompt section. Setting **Task notes** to **Off** further omits `experience` descriptions.

### Runtime observation compaction (`v0.7.0`–`v0.7.3`)

In multi-step tasks, per-step observations and screenshots dominate context usage more than static schemas. Introduced in `v0.7.0` and kept in `v0.7.3`:

- **Desktop and browser outline folding**: desktop `detailLevel: "outline"`, linear O(N) pruning, bilingual `focusQuery` subtree expansion, and unchanged static-chrome folding (-69% to -71% on repeat File Explorer/Notepad reads); browser outline compaction (-61.0% on complex pages) with same-document shell folding; lossless `@repeat(N)` homogeneous-sibling folding on both lanes; and `list_windows` noise trimming (-70.7%+).
- **Whole-response multi-item collection budget**: `batch.collectObservations` traverses multiple same-origin list/email items in one call under a `<10 KiB` UTF-8 budget, keeping short bodies intact, applying 7:3 head+tail truncation to long items, and folding repeated headers/footers.
- **OCR budgets, PNG Sub filter, and exact frame dedup**: `budgetOcr` trims oversized OCR word lists; PNG Filter Type 1 (Sub) + `level: 4` shrinks lossless UI frames by ~56.8%; `screenshot(skipIfUnchanged: true)` skips duplicate frames by exact frame hash (attaching 64-bit `dHash` similarity metadata).
- **KV-cache-friendly `RoleKV` host compaction**: in DSH, keeps 3-tier evidence (`keepEvidence = 6`, compacting older items into <= 560-char non-sensitive digests) and folds `wincu` temporary screenshots at quantized `stride = 6` boundaries to the latest 1 full-resolution image (leaving user-uploaded images untouched), cutting 20-step prefix mutations from 17 to 3.
- **Error-only hints and working-memory anchors**: `v7.recovery.learnedHint` attaches only on errors/blocks (zero overhead on success), and tasks past 5 steps receive a redacted working-memory anchor (<= 350 chars).

## Management tool `tools` (12 operations)

In `v0.7.3`, `windows_computer_use_tools` exposes **12 operations** across four groups:

### 1. Tool discovery and on-demand loading (5)

```json
{"operation":"list"}
{"operation":"describe","names":["drag"]}
{"operation":"enable","names":["screenshot","click"]}
{"operation":"enable","names":["*"]}
{"operation":"disable","names":["drag"]}
{"operation":"reset"}
```

| Operation | What it does |
|---|---|
| `list` | Lists the tool catalog with each tool's `enabled` and `available` state |
| `describe` | Reads one tool's full description and original parameter schema without starting PowerShell |
| `enable` | Loads tools you have allowed; `["*"]` loads all allowed tools at once |
| `disable` | Temporarily unloads tool definitions (`tools` itself stays loaded) |
| `reset` | Restores your saved startup set |

- The wildcard `*` must be used alone and cannot be used with `list`, `describe`, or `reset`.
- Names accept short names or full original names; any invalid name fails the whole request without partial changes.
- Loaded state belongs only to the current MCP server process and never rewrites saved settings; reconnecting returns to the saved preset.
- Tool list changes emit standard `notifications/tools/list_changed` notifications; clients that do not handle them need a manual refresh or reconnect.

### 2. Task-scoped extension tab borrowing (2, requires extension `0.2.0`)

| Operation | Arguments and behavior |
|---|---|
| `browser_borrow` | Takes `taskId` (1–128 chars), optional `browserId`, and `tabs` (1–20 entries of `{ browserTab \| tabId, access?: "read_only" \| "read_write" }`, default `read_only`) to request user-approved borrowing of already-open non-incognito tabs. Blocks downloads on `read_only` leases and never closes user-owned tabs |
| `browser_return` | Takes `taskId` (and optional `browserId`) to return all tabs borrowed by that task |

- Both operations are omitted when **Browser control** is disabled. Older `0.1.2` extensions return `BROWSER_EXTENSION_UPGRADE_REQUIRED` (**Computer Use Win Browser Connector `0.2.1`** is live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) for Firefox 142+ `computer-use-win@computeruse.win`—also available as a signed `.xpi`, with unsigned ZIP/`about:debugging` for temporary debugging only—and rolling out on Microsoft Edge Add-ons and the Chrome Web Store, where `0.2.0` remains compatible with `v0.7.3`).

### 3. Cross-lane artifact management (4)

| Operation | What it does |
|---|---|
| `list_artifacts` | Lists session-scoped `$artifact:<id>` tokens and verification status |
| `register_artifact` | Registers a disk-verified regular local file as a session-scoped `$artifact:<id>`, enforcing path fences, Privacy curtain checks, and the 45 blocked executable/macro extensions while preserving MOTW and CaMeL taint monotonically |
| `rename_artifact` | Renames a registered artifact within policy bounds and updates its record |
| `reverify_artifact` | Re-runs identity and streaming full-file SHA-256 verification (up to 256 MiB) on an in-place edited artifact, recording `child_revision` lineage |

### 4. Local PDF printing (1)

| Operation | What it does |
|---|---|
| `print_to_pdf` | Separates physical printers (Class A high-risk) from local `Microsoft Print to PDF` / `WPS PDF`, handling two-stage `splwow64.exe` / `PrintDialog.exe` Save Print Output As `#32770` dialogs cleanly |

## Key observation and action enhancements (`v0.7.0`)

### Inline `expectEffect` (13 declarative kinds)

`click`, `invoke`, `set_value`, `type_text`, `keypress`, `scroll`, and `batch` steps accept `expectEffect: { kind, match?, timeoutMs? }` (`timeoutMs` 50–15000 ms) to verify expected post-action transitions inline. Unexpected redirects, modals, or missed transitions report `TRANSITION_MISMATCH`:

| Group | Supported `kind` values |
|---|---|
| Page and URL (4) | `same_page_update`, `url_prefix`, `url_contains`, `url_change` |
| Text and values (3) | `text_appear`, `text_disappear`, `value_equals` |
| Dialogs and windows (3) | `dialog_open`, `dialog_close`, `window_change` |
| Tabs, downloads, and network (3) | `tab_open`, `download_start`, `network_response` |

### Inline post-action `observeAfter`

`click`, `double_click`, `move`, `drag`, `scroll`, `type_text`, `keypress`, `invoke`, `set_value`, and `launch_app` accept optional `observeAfter` (`none` / `delta` / `outline`) and `focusQuery` to attach post-action state inline, saving an extra observation round-trip. Post-navigation browser `observeAfter` waits for bounded `load` plus blocking-XHR completion.

### `wait_for` conditions (6)

`wait_for` supports **6** `condition` values:

| `condition` | Scope and behavior |
|---|---|
| `window` | Desktop: native window enumeration (default) |
| `element` | Desktop / browser: bounded UIA or DOM control query |
| `text` | Desktop (OCR) / browser (page text search) |
| `url` | Browser: waits for URL change (never echoes query tokens in results or diagnostics) |
| `network_idle` | Browser: waits for network idle (returns `BROWSER_NETWORK_UNAVAILABLE` if network monitoring is unavailable) |
| `network_status` | Browser: waits for matching network response status (returns `BROWSER_NETWORK_UNAVAILABLE` if unavailable) |

### Coordinate inspection `element_info(x, y)`

`element_info` accepts either `elementId` or coordinates `(x, y)` (physical screen pixels on desktop, CSS viewport pixels on `browserTab`):
- On browser coordinates, returns Top-4 `nearbyInteractive`, pointer `cursorKind`, and a 3-level `containmentChain`, flagging crowded tiny controls with `COORDINATE_AMBIGUOUS_MICROTARGET`.
- With `includeStructuredExcerpt: true`, returns a bounded read-only UIA table/grid (up to 40 rows), Office/WPS COM (`<= 350 ms`), File Explorer, or browser table excerpt.

### Targeted `screenshot` options

- **Element cropping**: `elementId` with optional `padding` crops directly around a desktop or browser element (mutually exclusive with `fullPage`/`gridCell`); `clip` + `zoom` (1–4×) provides lossless ROI zoom.
- **Pixel coordinate grid `grid: "coords"` (`#165`)**: draws translucent pixel-coordinate ruler lines (`gridStep` 4–1000 default 50, `gridMajorStep` 4–4000 default 200, `gridLabels` default `true`, 400 lines/axis union cap prioritizing major lines) for pure-bitmap windows (VMware, Hyper-V, VirtualBox, RDP, VNC) or browser viewports. Drawn only on the PNG returned to the model (never fed to OCR/`vision`) and live-masks visible password/OTP fields even on a first direct screenshot.
- **Exact frame-hash dedup**: `skipIfUnchanged: true` skips image bytes when the exact frame hash matches the previous capture, attaching 64-bit `dHash` similarity metadata.
- **Per-monitor HDR DXGI FP16 tone mapping (`v0.7.3`, `#235`/`#237`)**: detects true Windows HDR monitors individually (`IDXGIOutput6::GetDesc1`, distinguishing HDR from Win11 ACM SDR) with SDR content white-level calibration, captures FP16 linear frames via DXGI `DuplicateOutput1` on demand only for confirmed HDR displays (replacing only HDR regions in multi-monitor captures), suppresses the washed-out HDR warning on success, and enforces fresh privacy-curtain, credential-window, and topology (`WCU_DISPLAY_TOPOLOGY_CHANGED`) checks.

### Same-origin `<iframe>` body merging (`viewMode: "content"`)

On browser `snapshot` and `accessibility_tree`, `viewMode: "content"` extracts DOM text directly and merges body text from same-origin `<iframe>` documents.

### Cross-lane `$artifact:<id>` and bidirectional `$snippet:snp_<8hex>`

- **`$artifact:<id>`**: disk-verified browser downloads and verified desktop Save As files receive session-scoped `$artifact:art_<8hex>` tokens usable in `launch_app.arguments`, `set_value.value`, `type_text.text`, and `drag.files`. Every cross-lane resolution runs second-pass TOCTOU identity and streaming full-file SHA-256 verification (up to **256 MiB**), blocking tampering, cloud placeholders, and **45** executable/script/macro extensions.
- **Bidirectional `$snippet:snp_<8hex>`**: passes up to **256 KiB** of structured text/data between browser and desktop while inheriting CaMeL taint, warning on CSV/DDE formulas for spreadsheet targets, and never issuing snippets from password fields.

## Common conventions

- **Observe before acting**: get control IDs with `snapshot`, `accessibility_tree`, or `find`, then act by ID with `click`, `set_value`, and so on.
- **Name the window**: prefer `nativeWindowHandle` from `list_windows` over window title substrings.
- **Web pages**: pass the tab ID from `browserLane` in `list_windows` as `browserTab`. `set_value` on `new-tab` uses default routing; `dsh:new-tab` / `agent:new-tab` target the **Dedicated DSH browser**; `<browserId>:new-tab` targets a specific connected browser.
- **Coordinates**: desktop coordinates are signed physical screen pixels (not DPI-scaled; monitors left of or above the primary can be negative). Browser coordinates are CSS viewport pixels.
- **Screenshots**: returned as local PNG file paths in DSH (`WCU_IMAGE_MODE=file`); inline MCP image blocks by default standalone.
- **Dual-track outcome confidence**: from `v0.7.0`, actions return structured `v7` outcomes (`confirmed`, `unconfirmed`, `pending`, `rejected`) alongside legacy `verification`. Sent does not prove task success; confirm with `expectEffect`, `observeAfter`, or a read-only check.
- **Task list arguments**: every tool except `health` and `tools` accepts display-only `plan` (up to 8 strings, <= 40 chars each) and `task` (1–8). In **Plan** mode, the first call of each turn must include `plan`.

## Batch actions `batch`

`batch` runs 1–20 steps in one explicit desktop window or connected browser tab (Chromium or Firefox extension), supporting `click`, `double_click`, `move`, `drag`, `scroll`, `type_text`, `keypress`, `focus`, `invoke`, `set_value`, `wait`, `expect`, `scroll_until`, `backtrack`, and `bridge_wait_dialog`.

### Key execution and guard features (`v0.7.0`–`v0.7.3`)

- **Same-window desktop `batch` (`v0.7.3`, `#238`/`#245`)**: chains 1–20 steps inside one desktop window (find, click, input, tab switches, waits, and value readbacks) with `target.within` scoped lookups and `expect` state checks. Stops immediately on ambiguous targets, unmet checks, or interrupting modal dialogs and reports completed steps without automatically rolling them back; submissions, sends, deletions, payments, and app launches remain separate calls.

- **Whole-plan pre-validation**: validates schemas, settings restrictions, and CaMeL taint checks before the first action; stops on error, cancellation, or uncertain dispatch while keeping the completed prefix.
- **Read-only multi-item collection (`collectObservations: "content" | "outline"`)**: traverses multiple same-origin list or email items in a single browser call (supporting `Alt+ArrowLeft`/`Alt+ArrowRight` history navigation) under a `<10 KiB` UTF-8 budget, forbidding writes, downloads, and cross-origin transitions.
- **Read-only parallel execution (`parallel: true`)**: runs independent read-only browser steps concurrently with step-ordered results bounded by inline image count/byte limits (`BATCH_PARALLEL_IMAGE_BUDGET_EXCEEDED`).
- **Preconditions and scope envelopes (`precondition` / `scopeEnvelope`)**: checks `urlPrefix`, `windowTitleContains`, `targetState`, and `noActiveModal` before dispatch; out-of-scope actions or delayed redirects after trailing `wait` fail closed with `WCU_SCOPE_ENVELOPE_VIOLATION`.
- **Declarative scrolling (`scroll_until`)**: scrolls a desktop or browser page/container (`containerElementId` or `elementId` alias, `maxScrolls` 1–15 default 8, `stopAtBottom` default `true`) until `find` matches or the end is reached, with zero dynamic JS.
- **Final observation and readback (`finalObservation` / `readBackIds`)**: selects `auto | delta | outline | tree | screenshot | ocr | none` and reads back up to 8 control values.
- **Post-navigation trailing `wait` / `wait` + `expect`**: allows a trailing `wait` or `wait` + `expect` after a browser navigation step (`afterLastStep: "navigation"`), surfaces sanitized `downloads[]` (`$artifact:<id>`), and still blocks post-`wait` non-`expect` write steps.
- **Bounded `backtrack` and `bridge_wait_dialog`**: `backtrack` rolls back along the BEAP `StateGraph` up to a hard maximum of 5 steps (`BACKTRACK_LIMIT_EXCEEDED`), refusing to cross irreversible actions (`BACKTRACK_IRREVERSIBLE_BARRIER`); `bridge_wait_dialog` waits for and binds browser-triggered `#32770` / WPS Qt native OS dialogs.
- **Tab aliases and virtual-list targets**: `saveTabAs` / `$alias:<name>` binds newly opened tabs inside the same batch; `target` supports multi-column virtual-list `rowText`, `nth`, and `match: "one" | "first" | "last" | "all"`.

### Management parameters: `testCase`, `recipe`, `experience`

| Argument | Operations | Purpose |
|---|---|---|
| `testCase` | `save`, `list`, `show`, `run`, `start_record`, `stop_record`, `list_drafts`, `save_draft`, `discard_draft`, `import_devtools` | `version: 2` saved workflows (browser, desktop, and hybrid pipelines, 7-tier `SelectorBundle`/`UiaSelectorBundle`, controlled read-only self-healing capped at 3 heals/run while write/risky steps forbid self-healing, dynamic `$artifact:download_N` binding), see [Workflows and Learning](Workflows-and-Learning) |
| `recipe` | `list`, `show`, `run`, `dry_run` | Declarative local JSON site recipes (7 built-in read-only public-site recipes including `github-repo-meta` and `arxiv-paper-meta`, zero scripts or symlinks) |
| `experience` | `list`, `save`, `forget`, `recent` | **Task notes** (saving from tainted or unconfirmed turns requires `WCU_MEMORY_WRITE_APPROVAL`) |

## Related pages

[Settings Guide](Settings-Guide) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Error Codes](Error-Codes) · [Architecture](Architecture)
