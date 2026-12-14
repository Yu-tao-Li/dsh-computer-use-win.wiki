[简体中文](工具参考) | **English**

The plugin provides 26 MCP tools: 25 action tools plus 1 management tool, `tools`. This page is an overview; the `tools/list` returned by the server is authoritative for each tool's full parameters, see the repository document [MCP tools](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/mcp-tools.md).

## Naming

- A tool's original name is `windows_computer_use_<name>`, for example `windows_computer_use_click`.
- In DSH, the bridge adds the prefix `mcp__wincu__`, for example `mcp__wincu__windows_computer_use_click`.
- Below, only short names are used, for example `click`.

## Tools at a glance

The **Lite** column marks the 12 tools in the Lite preset. Tools marked "desktop only" are hidden when **Desktop control** is off.

### Screen and content

| Tool | Settings name | What it does | Lite |
|---|---|---|---|
| `health` | Check connection | Checks whether the desktop tools are available | |
| `snapshot` | Screen and controls | Shows the image and the UI controls together | |
| `accessibility_tree` | Read UI controls | Shows the control structure of a window | |
| `find` | Find controls | Finds controls by text or type | ✓ |
| `element_info` | Inspect a control | Reads a control's properties and available actions | |
| `ocr` | Read screen text | Recognizes text and its position in the image (desktop only) | ✓ |
| `screenshot` | Take a screenshot | Shows the image of a window or the desktop | ✓ |

### Mouse and keyboard

| Tool | Settings name | What it does | Lite |
|---|---|---|---|
| `click` | Click | Clicks a control or a screen position | ✓ |
| `double_click` | Double-click | Double-clicks a control or a screen position | |
| `move` | Move pointer | Moves the pointer to a position | |
| `drag` | Drag | Drags along a path | |
| `scroll` | Scroll | Scrolls a page or control | ✓ |
| `type_text` | Type text | Types text at the current input position | ✓ |
| `keypress` | Press keys | Sends keys or key chords | ✓ |

### Windows and controls

| Tool | Settings name | What it does | Lite |
|---|---|---|---|
| `list_windows` | List windows | Finds open windows and also lists browser tabs | ✓ |
| `launch_app` | Launch an app | Starts an app that stays usable after the tool returns (desktop only) | ✓ |
| `activate_window` | Activate a window | Brings the target window to the front | |
| `move_window` | Move a window | Changes a window's position on screen (desktop only) | |
| `close_window` | Close a window | Asks the app to close a window | |
| `focus` | Focus a control | Moves input focus to a control | |
| `invoke` | Use a control | Invokes a button, option or expand action | |
| `set_value` | Set a control value | Fills an editable control directly; opens a URL on `new-tab` | |

### Waiting and tool management

| Tool | Settings name | What it does | Lite |
|---|---|---|---|
| `wait` | Wait briefly | Waits for a given time, then continues | |
| `wait_for` | Wait for a target | Waits for a window, control or text to appear | ✓ |
| `batch` | Batch actions | Runs planned actions in order and stops on anything unexpected; also manages workflows and learning notes | ✓ |
| `tools` | Tool reference and management | Shows descriptions; loads or unloads allowed tools | ✓ |

## Loading presets

Choose under **Settings → Computer Use → Work mode → Tool loading**:

| Preset | Loaded at start | Best for |
|---|---|---|
| **All** (default) | 26 | Chats that use computer use often |
| **Lite** | 12 common tools | Saving some context |
| **Lazy** | Only `tools`; the rest load on demand | Chats that rarely use computer use |
| **Custom** | The tools you tick | Exposing only some capabilities |

- 0.6.4 briefly defaulted to Lazy. On 0.6.5, Lazy took about 30% longer than All for the same task (it first calls the management tool several times, and changing tool lists invalidate the prompt cache), so the default went back to All.
- Lazy applies a 64 KiB observation budget by default.
- Tools you turn off do not appear in the tool list, and calling one directly returns `TOOL_DISABLED_IN_SETTINGS`. The agent cannot turn them back on through the management tool.
- Switching presets keeps your custom ticks, and changes take effect after the current action.

### Size of the tool definitions

Measured on 0.6.11 with `node test/measure-tool-context.mjs --write` (UTF-16 characters, not tokens):

| Scenario | Tools | Tool definitions | Initialization instructions |
|---|---|---|---|
| All | 26 | 34,833 | 4,389 |
| Lite | 12 | 17,784 | 4,389 |
| Lazy | 1 | 703 | 4,861 |
| Browser Use only | 23 | 15,881 | 3,105 |
| Browser Use only + Lazy | 1 | 701 | 3,491 |
| Desktop control only | 26 | 33,047 | 1,889 |
| Both off | 1 | 515 | 0 |

The data comes from the repository's [`docs/tool-context-sizes.json`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/tool-context-sizes.json). With **Learning** set to **Off**, the All and Lite tool definitions are each about 380 characters smaller.

## Tool management

Operations of the management tool `tools`:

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
| `describe` | Reads one tool's full description and parameter schema without starting PowerShell |
| `enable` | Loads tools you have allowed; `["*"]` loads all allowed tools |
| `disable` | Unloads tool definitions for now |
| `reset` | Returns to your saved startup set |

- The wildcard `*` must be used alone and cannot be used with `list`, `describe` or `reset`.
- Names can be short names or full original names. An invalid name fails the whole request; nothing is partly changed.
- The loaded state belongs only to the current plugin service and does not rewrite your settings; after a reconnect it returns to the saved preset.
- When the tool list changes, the server sends the standard `notifications/tools/list_changed` notification. Clients that ignore it need to refresh the tool list or reconnect by hand.

## Common conventions

- **Observe before acting**: get control IDs with `snapshot`, `accessibility_tree` or `find`, then act by ID with `click`, `set_value` and so on; this is more reliable than coordinates.
- **Name the window**: target a window with the `nativeWindowHandle` from `list_windows`; it is more precise than the window title.
- **Web pages**: pass the tab ID from `browserLane` in `list_windows` as `browserTab`, and the same tools work on web pages. `set_value` on `new-tab` opens a URL (by the default routing); on `dsh:new-tab` it always opens in the DSH browser.
- **Coordinates**: desktop coordinates are physical pixels of the target desktop (not DPI-scaled), and monitors to the left of or above the primary one can be negative. Coordinates in web pages are CSS pixels.
- **Screenshots**: screenshots come back as local PNG file paths.
- **How much a result proves**: results distinguish "sent" from "effect observed". Sent does not mean the task succeeded; observe again to confirm.
- **Task list arguments**: every tool except `health` and `tools` accepts the display-only `plan` (up to 8 items of at most 40 characters each) and `task` (1–8). In **Plan** mode, the first call of each turn must include `plan`.

## Batch actions `batch`

`batch` runs 1–20 actions in order in one explicit window or tab: `click`, `double_click`, `move`, `drag`, `scroll`, `type_text`, `keypress`, `focus`, `invoke`, `set_value` and `wait`, plus `expect` in web pages.

- The whole plan is validated before running. It stops on any error, cancellation or uncertain result, keeping the completed steps.
- When it detects navigation, a dialog, the target closing or a new window, it stops before the next step. Navigation caused by the last step counts as finishing normally.
- At the end it returns each step's status and one final observation.

`batch` also handles two kinds of management:

| Argument | Operations | Purpose |
|---|---|---|
| `testCase` | `save`, `list`, `show`, `run`, `start_record`, `stop_record`, `list_drafts`, `save_draft`, `discard_draft`, `import_devtools` | Saved workflows, see [Workflows and Learning](Workflows-and-Learning) |
| `experience` | `list`, `save`, `forget`, `recent` | Learning notes |

## Related pages

[Settings Guide](Settings-Guide) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Architecture](Architecture)
