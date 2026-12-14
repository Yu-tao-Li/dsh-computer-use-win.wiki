[简体中文](架构概览) | **English**

This page is for readers who want to know the plugin's internals or contribute: what each component does, how a call travels, and where the code is. More implementation details are in the repository document [Architecture](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/architecture.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/architecture-en-dark.png">
  <img alt="Architecture: DSH connects to the MCP server mcp/server.mjs over stdio through the official MCP bridge; web calls go to the browser lane mcp/browser.mjs and desktop calls go to the PowerShell desktop backend scripts/windows-uia.ps1; a separate takeover helper, scripts/windows-takeover.ps1, handles the banner, pointer, overlay and Esc." src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/architecture-en-light.png">
</picture>

## The work loop

Each step goes through four stages:

1. **Look**: read windows, tabs, the control tree and the page outline, using OCR when needed.
2. **Locate**: find the button, input box or page element to act on.
3. **Act**: act on controls or the page in the background first, borrowing the mouse and keyboard briefly only when needed.
4. **Confirm**: wait for the expected change and check it.

Input actions usually only report "sent" (`verification: "sent"`); when `wait_for` sees the expected change, the result is "observed" (`verification: "observed"`).

## Components

| Component | Code | What it does |
|---|---|---|
| Plugin adapter | `mcp/dsh-plugin.mjs` | Connects to DSH: syncs global and per-chat settings, makes sure only one chat uses the desktop at a time, pushes progress to the overlay, handles approvals |
| Settings page and UI | `client/src/main.js` → built into `mcp/client.js` | The settings page, the task list in the chat, the step summary and screenshot links |
| MCP server | `mcp/server.mjs` | Exposes tools by preset, validates arguments and approvals, loads the browser and vision modules on demand, manages workflows and notes |
| Browser lane | `mcp/browser.mjs` and others | Reads and writes pages inside the server process: Native Messaging for the extension, CDP for the DSH browser, WebDriver BiDi for Firefox |
| Desktop backend | `scripts/windows-uia.ps1` | A long-running PowerShell process that runs UI Automation, mouse and keyboard, windows, screenshots and OCR from a queue, and is recycled after 10 idle minutes |
| Takeover helper | `scripts/windows-takeover.ps1` | A separate process that draws the banner, the DSH pointer and the progress overlay, and listens for Esc directly so it can stop at once even while the desktop backend is busy |
| Browser extension | `extension/`, `extension-host/` | The Chrome / Edge extension, and the connector program compiled on this PC |
| Local icon detection | `scripts/visual-controls.py` and others | An optional Python worker that runs OmniParser icon detection |

## How a call travels

**Desktop calls**: DSH → the official MCP bridge (stdio) → `mcp/server.mjs` validates arguments and approvals → the desktop backend runs it → the result and evidence come back.

- The server validates calls against the same schemas it advertises; unknown properties, wrong types and out-of-range values fail before anything runs.
- Reads, web actions and element actions that can run in the background start no takeover cues and do not take Esc; only calls that really use the mouse or keyboard turn on the cues.
- Element actions try the background way first; if real input turns out to be needed, the backend throws `WCU_NEEDS_INPUT` before sending any input, and the server runs the call again the normal way.
- Control tree reads have node, depth and time limits. When an app hangs, a watchdog retires the backend process and continues with a new one.

**Web calls**: calls with `browserTab` or a web element ID go straight to the browser lane inside the server process, without the PowerShell backend. Actions on each tab run one at a time, in order.

**Virtual machines**: in Virtual machine work mode, the desktop backend runs inside the VM or remote Windows, and screenshots are copied back to the host.

## Safety-related design

- `mcp/policy.mjs` recognizes sensitive calls in DSH and enforces the policy directly when standalone. Approvals from DSH are signed, bound to the exact arguments and usable once; when the state is unavailable, everything is refused.
- Each real input action holds a named mutex scoped to the current user session until keys are released and the foreground is restored.
- Pasting uses delayed clipboard rendering, marked to stay out of clipboard history and the cloud clipboard, and the previous content is restored afterwards.
- Password, code and card fields in web pages are redacted by `mcp/page-values.mjs`, which returns only their length.

See [Safety and Privacy](Safety-and-Privacy).

## Code map

| Folder | Contents |
|---|---|
| `mcp/` | The Node side: MCP server, DSH adapter, browser lane, settings, policy, workflows, learning, updates, diagnostics |
| `scripts/` | The PowerShell desktop backend, the takeover helper, VM connections (Hyper-V, Windows Sandbox, VirtualBox), the vision worker, local workflow commands |
| `client/` | Source of the settings page and chat UI (`src/`) and the Chinese and English strings (`strings/`) |
| `extension/` | The Browser Connector extension (Manifest V3) |
| `extension-host/` | The extension's native connector program (C# source compiled on this PC at install time; a Node fallback) |
| `docs/` | Documents on settings, browsers, tool loading and more, plus technical documents under `docs/wiki/` |
| `test/` | Test suites and fixtures; the entry point is `test/run-tests.mjs` |
| `assets/` | Screenshots and diagrams; `assets/diagrams/render.mjs` regenerates the diagrams |

Key files:

| File | What it does |
|---|---|
| `mcp/catalog.mjs` | Tool catalog, groups, the Lite preset and the `isQuietCall` check |
| `mcp/settings-schema.mjs` | Every setting, its default and its allowed range |
| `mcp/vm-backends.mjs` | Choosing and checking VM backends |
| `mcp/test-cases.mjs` | Storing and running saved workflows |
| `mcp/experience.mjs`, `mcp/experience-learner.mjs` | Storing and reviewing learning notes |
| `mcp/npm-update.mjs` | One-click updates on the settings page |
| `mcp/diagnostics.mjs` | The diagnostics file exported by **Report a problem** |

## Related pages

[Development Guide](Development-Guide) · [Tools Reference](Tools-Reference) · [Safety and Privacy](Safety-and-Privacy)
