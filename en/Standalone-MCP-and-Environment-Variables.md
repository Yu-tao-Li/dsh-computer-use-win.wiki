[简体中文](独立-MCP-与环境变量) | **English**

In addition to native **DeepSeek Harness** (DSH) integration, Computer Use Win (`dsh-computer-use-win` `v0.7.3`) is a zero-third-party-dependency local `stdio` MCP server supporting **multiple Windows AI Harnesses** — including **Antigravity**, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, as well as OpenCode, Windsurf, Cline, VS Code, Gemini CLI, ZCode, Kimi Code, AutoClaw, LobsterAI, Hermes Agent, Goose, Kilo Code, GitHub Copilot, and any local `stdio` MCP client.

This page covers the single-package layout and default isolation guarantee, multi-harness setup (`wcu-install`), standalone settings and per-instance stop (`wcu-settings`), differences from running in DSH, and environment variables. For full bilingual prompts and setup notes, see [`docs/multi-harness.md`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/multi-harness.md).

## Single-package layout and default isolation

Requirements: Windows 10/11 and Node.js 22 or newer.

- **One npm package (`dsh-computer-use-win@0.7.3`)**: ships the DSH plugin together with three CLI commands—`wcu-mcp` (local `stdio` MCP server, `mcp/server.mjs`), `wcu-settings` (standalone settings and recovery, `mcp/settings-web.mjs`), and `wcu-install` (setup helper and Antigravity templates for multiple Windows AI harnesses).
- **Strictly dormant by default**: bundled multi-harness adapters and templates are **never loaded, never probe installed software, make zero network requests, and never write external configs** when installing the plugin, starting DeepSeek Harness, starting MCP, opening Settings, or expanding the bottom **Configure other AI clients** card (`22 presets · Any MCP`). They run only when you explicitly invoke `wcu-install` or `wcu-settings web --harness <id>`.

Install globally with one command so volatile `_npx` cache paths are avoided; future `npm install -g dsh-computer-use-win@latest` upgrades all configured clients in place after restart without editing any client config:

```powershell
# Single-package global install providing wcu-mcp, wcu-settings, and wcu-install
npm install -g dsh-computer-use-win
```

If you already use DeepSeek Harness Desktop, you can also open the standalone **Configure other AI clients** card (`22 presets · Any MCP`, with an A–Z searchable client picker `#230`; zero scanning, zero network requests, zero writes) at the bottom of **Settings → Computer Use** to pick from quick picks (Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder) or search all 22 presets, copy the single-package install and `--dry-run` preview commands, or copy a setup prompt for DSH; any other MCP client also connects directly via `wcu-mcp`.

### Manual `stdio` MCP configuration

Any local `stdio` MCP client can also invoke the globally installed `wcu-mcp` binary (or `node.exe` + `<global-npm-root>/dsh-computer-use-win/mcp/server.mjs`) directly with `WCU_HARNESS_ID` for isolated storage and overlay branding:

```json
{
  "mcpServers": {
    "wincu": {
      "command": "wcu-mcp",
      "args": [],
      "env": {
        "WCU_HARNESS_ID": "antigravity",
        "WCU_TOOL_MODE": "full"
      }
    }
  }
}
```

> Using `npx -y dsh-computer-use-win` still works for quick trials, but global installation is recommended for stable paths and in-place upgrades.

## Multi-harness setup (`wcu-install`, multiple Windows AI Harnesses)

`wcu-install` separates stable single-schema JSON configs from complex formats so it never performs lossy rewrites:

### Capability breakdown (Antigravity first)

| Integration mode | Count | Harness IDs | Behavior |
|---|---:|---|---|
| **Safe JSON auto-merge (`safe_auto_write`)** | 7 | `cursor`, `vscode`, `gemini-cli`, `windsurf`, `cline`, `claude-code` (+ `--use-cli`), `claude-desktop` | Serialized by the `#167` OS-kernel exclusive lock; enforces strict UTF-8 and lossless number checks, preserves BOM/CRLF/indentation, keeps private backups outside synced folders, tracks manifest hashes, and falls back to `snippet_only` on comments, symlinks, or unsafe numbers |
| **Exact snippet (`snippet_only`)** | 15 | **`antigravity`**, `openclaw`, `workbuddy` (CodeBuddy), `trae` (International/CN), `qoder`, `opencode` (JSONC), `zcode`, `kimi-code`, `autoclaw`, `lobsterai`, `hermes` (YAML), `goose` (YAML), `kilocode` (JSONC), `copilot` (CLI), `codex` (TOML + `--use-cli`) | Emits exact JSON/JSONC/TOML/YAML snippets and target paths without rewriting native multi-format files |
| **Built-in overlay branding / generic `stdio`** | 2+ | `qwen-work` (QwenWork), `doubao-work` (Doubao Work), and any custom local `stdio` client | Enter `node.exe`, `.../dsh-computer-use-win/mcp/server.mjs`, and `WCU_HARNESS_ID=<id>` in the client's custom `stdio` MCP form |

> Clients that only accept remote SSE URL connectors (such as Baidu DuMate) cannot launch local `stdio` servers directly. By design, Computer Use Win does not expose an unauthenticated local HTTP/SSE control plane.

### Common `wcu-install` commands

```powershell
# List all 22 curated targets and detect installed local clients
wcu-install list
wcu-install detect

# Zero-write preview (redacted path & changed keys), then generate snippet or merge safely
wcu-install install antigravity --dry-run --json
wcu-install install cursor --dry-run --json
wcu-install install cursor

# Antigravity native plugin (SHA-256-guarded, external browser priority + settings launcher) & skill template
wcu-install plugin antigravity --dry-run
wcu-install plugin antigravity --prefer-external-browser on
wcu-install skill antigravity

# Launch the local Web Settings UI for a harness
wcu-install settings antigravity

# Safe uninstall (removes only manifest-tracked, unedited entries with backup)
wcu-install uninstall cursor --dry-run
wcu-install uninstall cursor

# Client setup diagnostics and opt-in update check (reports runtimeVersion and kitVersion separately)
wcu-install doctor
wcu-install check-update
```

## Standalone settings, localhost Web UI, and per-instance stop (`wcu-settings`, `#179`)

Outside DSH, Computer Use Win provides isolated per-harness data, dynamic progress-overlay branding, and per-instance stop controls:

- **Strict per-harness isolation + shared extension root**: each standalone client isolates settings, workflows, and task notes under `%LOCALAPPDATA%\win-computer-use\harnesses\<WCU_HARNESS_ID>` (default namespace `wincu` when `WCU_HARNESS_ID` is unset, or explicit `WCU_DATA_DIR`), completely separate from DSH (`%USERPROFILE%\.dsh\dsh-computer-use-win`). Edge / Chrome / Firefox 142+ Native Messaging host registration (Firefox registers `com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts`) remains shared per Windows user so pairing never overwrites across clients.
- **Dynamic progress-overlay branding and per-instance stop (`#179`)**: the native progress overlay shows the active client brand (for example, `Antigravity is using your PC`) with whitelisted action summaries and active call count only — never raw arguments, window titles, URLs, or model reasoning. Clicking **Stop this instance** or pressing `Pause` stops only that Computer Use Win instance without broadcasting to other running harnesses (physical `Esc` stays global for foreground desktop actions).
- **Explicit human recovery (never silent)**: errors from a stopped standalone instance print the exact `wcu-settings resume` command with `--harness` and `--pid`. Run it in your terminal or restart that MCP server to resume.

### `wcu-settings` CLI subcommands

```powershell
# Inspect, update, or reset standalone settings (applies on save vs restart required clearly separated)
wcu-settings get --harness antigravity
wcu-settings set progressOverlayOpacity 85 --harness antigravity
wcu-settings set toolPreset lite --harness antigravity
wcu-settings reset --harness antigravity

# Resume a stopped standalone PID (or explicit --all for that namespace)
wcu-settings resume --harness antigravity --pid <PID>
wcu-settings resume --harness antigravity --all

# Start the short-lived hardened localhost Web Settings UI (127.0.0.1 only; includes Environment check, owner ACL gating, safe corrupt-config backup/recovery #228, shows "Local settings saved" on save, idle auto-exit)
wcu-settings web --harness antigravity

# Standalone environment check and opt-in update check
wcu-settings doctor --harness antigravity
wcu-settings check-update
```

### Difference among the 4 status and diagnostic entry points

| Entry point | What it checks | Notes |
|---|---|---|
| DSH Settings **Service status → Show details** (**Refresh**) | Live 4-layer service and connection status | Shows desktop service, local extension connection, browser extension connection, and tab status inside DSH |
| DSH chat **`/wincu doctor`** (**Connection diagnostics**, **Recheck**) | Live 4-layer connection diagnostics | Zero model tokens; reports all 4 layers and provides **Copy troubleshooting summary** |
| Standalone Web UI **Environment check** (**Recheck**) / **`wcu-settings doctor`** | Static local environment & permissions | Checks Node.js (`>=22`), local desktop helper files, client settings state, and extension connection files (optional) — **distinct from live browser connection diagnostics**; CLI `wcu-settings doctor` also reports named-pipe elevation status |
| **`wcu-install doctor`** | Standalone client setup configs | Checks installed MCP client configuration files, manifests, and setup status |

### Automatic Browser Connector (`0.2.0` / `0.2.1`) connection in standalone mode

When the per-user Native Messaging host for **Computer Use Win Browser Connector** is already registered (`browser-host/secret` present with no symlinks/junctions), standalone `wcu-mcp` automatically discovers and connects to the shared per-user Named Pipe Broker (set `WCU_BROWSER_EXTENSION=0` to opt out).

- **Extension version & browser status (`v0.7.3` / `0.2.1`, zero new browser permissions)**:
  - **Firefox 142+ MV3 add-on `0.2.1`** (`#186`, `#246`/`#247`, `#249`, Gecko ID `computer-use-win@computeruse.win`): **live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** and also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for persistent offline install (unsigned ZIP / `about:debugging` is for temporary debugging only); registers `com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts` (`v0.7.3` detects official non-default drive Firefox installs automatically); supports 3 access tiers, 30-min in-memory same-origin grants, boolean cross-session `leasedElsewhere` tab status, 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics** — Demo recording excluded), Privacy curtain, Class A/B gates, and multi-client session isolation; declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`); distinct from experimental headless Firefox WebDriver BiDi.
  - **Microsoft Edge Add-ons & Chrome Web Store**: **`0.2.1`** is rolling out via store review (updating automatically with `leasedElsewhere` and `#189` Activity history), while **`0.2.0` remains live and compatible with `v0.7.3`** (also works on Brave, `#197`/`#198`; offline Chromium ZIP is available at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`, and `v0.7.3`'s bundled developer-mode `browser-extension\` folder ships `0.2.1`; `v0.7.3` brokers also track `leasedElsewhere` bidirectionally for `0.2.0`).
- **Elevated named pipe fix (`v0.7.1`, `#187`, `#188`) & ACL gating (`v0.7.2`, `#222`, `#228`)**: when an elevated primary server creates a local Windows named pipe while the browser runs the native host under standard privileges, `v0.7.1` appends only the minimal current-user client read/write ACE `0x0012019B` to elevated primary pipes (excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, and `WRITE_OWNER`, and never granting `Everyone`/`Anonymous` write access); `wcu-settings doctor` Layer 2 retains boolean elevation status and surfaces redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED` without modifying NTFS ACLs. In `v0.7.2`, standalone `wcu-settings web` also adds owner ACL gating and safe corrupt-config backup and recovery (`#228`).
- Older `0.1.2` installations stay compatible for basic single-client control, but multi-client Named Pipe Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` and `browser_borrow` / `browser_return` return `BROWSER_EXTENSION_UPGRADE_REQUIRED` until upgraded to **`0.2.0+`** (**`0.2.1`** recommended) from the store.

## How it differs from using it in DSH

| | In DSH | Standalone (non-DSH harnesses) |
|---|---|---|
| Settings | DSH Settings page (top **Service status** bar with **Show details**, **Work mode and tools**, etc.) | `wcu-settings` (CLI + local `127.0.0.1` Web UI with **Environment check** and **Local settings saved** confirmation) + environment variables |
| Data directory | `%USERPROFILE%\.dsh\dsh-computer-use-win` (override root via `DSH_HOME`) | `%LOCALAPPDATA%\win-computer-use\harnesses\<WCU_HARNESS_ID>` (default `wincu`) or explicit `WCU_DATA_DIR` |
| Default tools | All 26 (switchable in Settings) | All 26 (adjust via `wcu-settings`, `WCU_TOOL_MODE`, or `WCU_ENABLED_TOOLS`) |
| Sensitive actions (reading local files, uploads, launching programs with arguments, etc.) | DSH asks for approval | **Refused by default**; allow explicitly via environment variables |
| Screenshots | Returned as local PNG paths (`WCU_IMAGE_MODE=file`) | Inline MCP image content by default (opt into `WCU_IMAGE_MODE=file`) |
| Progress overlay | Shown across the DSH turn | Shown per call with dynamic harness branding (e.g. `Antigravity is using your PC`) |
| After a stop | Next turn resumes automatically | Per-instance stop (**Stop this instance** / `Pause`) halts only that PID until `wcu-settings resume --harness <id> --pid <PID>` (or `--all`) or restart; physical `Esc` stays global |
| Browser extension | Automatically registered and attached via per-user Named Pipe Broker (Edge / Chrome / Firefox 142+) | Automatically reuses the shared per-user Named Pipe Broker (Edge / Chrome / Firefox 142+; multi-client sharing requires `0.2.0`; Chrome `0.1.2` returns `EXTENSION_UPGRADE_REQUIRED`) |
| Tool list changes | DSH bridge refreshes automatically | Client must handle `notifications/tools/list_changed`, or refresh/reconnect manually |

## Environment variables

> **Note**: In DSH, most values below are generated by the settings page. Change them there instead of setting them manually.

### Harness identity, data isolation, and UI

| Variable | Description |
|---|---|
| `WCU_HARNESS_ID` | Lowercase harness namespace matching `^[a-z][a-z0-9-]{0,31}$` (e.g. `antigravity`, `cursor`, `qwen-work`, `doubao-work`; default `wincu`). Isolates data under `%LOCALAPPDATA%\win-computer-use\harnesses\<id>` and sets overlay branding; invalid values fail closed (`INVALID_HARNESS_ID`) |
| `WCU_DATA_DIR` | Explicit absolute local private NTFS data root taking precedence over `WCU_HARNESS_ID` and `DSH_HOME`. Validated fail-closed: refuses UNC/device paths, ADS, symlinks/junctions, and bare drive roots (`INVALID_WCU_DATA_DIR` / `WCU_DATA_ROOT_ACL_FAILED`) |
| `WCU_HARNESS_NAME`, `WCU_HARNESS_SHORT_NAME` | Optional custom overlay display name (up to 32 chars) and short name (up to 16 chars); display-only (sanitized against OS-security impersonation and reserved DSH names; never changes storage or policy) |
| `WCU_LOCALE` | Override UI and policy locale (e.g. `en-US`, `zh-CN`) |
| `WCU_WORK_MODE` | Override **Desktop mode**: `quiet` (Low disruption), `fast` (Foreground), or `direct` |
| `WCU_PROGRESS_OVERLAY=0` | Disable the native standalone **Progress overlay** |

### Tools and images

| Variable | Description |
|---|---|
| `WCU_TOOL_MODE` | `full` (default, **All** 26 tools), `lite` (**Essentials**: 11 common tools plus management), or `lazy` (**On demand**: starts only `tools` and loads the rest on demand) |
| `WCU_ENABLED_TOOLS` | JSON array of tool names, e.g. `["screenshot","wait"]`. Takes precedence over `WCU_TOOL_MODE`; empty array allowed; invalid names fail. With `lazy`, must include `tools` |
| `WCU_IMAGE_MODE` | Set to `file` so screenshots return only local PNG paths with no inline image content (default in DSH) |
| `WCU_PARALLEL_MAX_INLINE_IMAGES` | Maximum inline images returned by read-only `batch` (`parallel: true`), default `6` |
| `WCU_PARALLEL_MAX_INLINE_IMAGE_BYTES` | Maximum decoded bytes for inline images in read-only `batch` (`parallel: true`), default `4194304` (4 MiB) |

### Allowing sensitive actions and guards

Running standalone, the sensitive actions below are refused by default. Separate multiple values with a vertical bar `|`.

| Variable | Description |
|---|---|
| `WCU_ALLOWED_FILE_ROOTS` | Local folders pages may read |
| `WCU_ALLOWED_UPLOAD_ROOTS` | Local folders that may be uploaded from |
| `WCU_ALLOWED_LAUNCH_PROGRAMS` | Programs that may be launched with arguments (exact paths) |
| `WCU_ALLOW_LAUNCH_ARGUMENTS=1` | Broadly allows launching programs with arguments; command interpreters and script hosts are still refused |
| `WCU_STRICT_IM_SEND_GUARD=1` | Enables the stricter IM send guard |
| `WCU_STANDALONE_TAINT_IDLE_MS` | Idle reset window for the standalone CaMeL taint ledger, 50–3,600,000 ms, default `90000` (90 s) |

Folder checks resolve NTFS junctions. Cloud metadata addresses, the local port of DSH's web service, and network paths are refused even when allowed.

### Failsafe

| Variable | Description |
|---|---|
| `WCU_FAILSAFE=0` | Turns off the screen-corner failsafe |
| `WCU_FAILSAFE_CORNER` | Coordinates of the failsafe point as `x,y` (default: top-left corner of the screen) |
| `WCU_FAILSAFE_RADIUS` | Size of the corner area, 1–100 pixels, default `12` |
| `WCU_FAILSAFE_HOLD_MS` | How long the pointer must rest there, 0–10000 ms, default `500` |

The active configuration is reported in `failsafeDetails` of the `health` result.

### Browser

| Variable | Description |
|---|---|
| `WCU_BROWSER_LANE=off` | Turns off the browser lane |
| `WCU_BROWSER_APP` | `default`, `edge`, `chrome`, `firefox` (experimental), or `custom` |
| `WCU_BROWSER_EXE` | Program path of the dedicated browser; takes precedence over `WCU_BROWSER_APP`. Firefox-family binaries use the Firefox BiDi lane; others start as Chromium |
| `WCU_BROWSER_HEADLESS=1` | Runs the dedicated browser headless (**Show dedicated browser window** is on by default) |
| `WCU_BROWSER_SIGNIN=1` | Keeps sign-ins in the dedicated browser (one profile per browser). Off by default |
| `WCU_BROWSER_PROFILE` | Where dedicated browser profiles are stored |
| `WCU_BROWSER_DOWNLOADS` | Where the dedicated browser saves downloads |
| `WCU_BROWSER_CDP_URL` | Also connect to this Chrome DevTools endpoint |
| `WCU_BROWSER_BIDI_URL` | WebDriver BiDi endpoint of a Firefox you started yourself; must be a local loopback address, e.g. `ws://127.0.0.1:9222/session` |
| `WCU_BROWSER_ATTACH_USER=1` | Allows connecting to your own Chrome or Edge through remote debugging (each connection still has to be allowed in the browser) |
| `WCU_BROWSER_EXTENSION=0` | Disables automatic standalone connection to the shared per-user Browser Connector Named Pipe |
| `WCU_BROWSER_EXTENSION_SETUP` | `0` or `1`: forces automatic registration of the extension's native-messaging host off or on |

When connecting Firefox with `WCU_BROWSER_BIDI_URL`, start Firefox with a dedicated automation profile, not your daily profile.

### Local icon detection

| Variable | Description |
|---|---|
| `WCU_VISION_PYTHON` | Path of the Python executable that runs icon detection |
| `WCU_VISION_MODELS` | Prepared model folder (for offline use) |
| `WCU_VISION_DEVICE` | `cpu` or `cuda` |
| `WCU_VISION_FALLBACK_MODE` | `auto` (detects when controls are sparse) or `explicit` (only when asked) |

Running standalone, icon detection needs both `WCU_VISION_PYTHON` and `WCU_VISION_MODELS`.

### Data and task notes

| Variable | Description |
|---|---|
| `DSH_HOME` | DSH data root. Under DSH, plugin data lives in its `dsh-computer-use-win` subfolder (default `%USERPROFILE%\.dsh\dsh-computer-use-win`), which also hosts the shared per-user browser extension root |
| `WCU_TEST_CASE_DIR` | Where saved workflows are stored |
| `WCU_EXPERIENCE_DIR` | Where **Task notes** are stored |
| `WCU_LEARNING_MODE` | `off` (Off), `explicit` (On request), or `auto` (Automatic), matching **Task notes** on the settings page |

## Related pages

[Tools Reference](Tools-Reference) · [Error Codes](Error-Codes) · [Safety and Privacy](Safety-and-Privacy) · [Development Guide](Development-Guide)
