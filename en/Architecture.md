[简体中文](架构概览) | **English**

This page is for readers who want to understand the plugin's internals or contribute: what each component does, how a call flows, and where the code lives. Deeper implementation details are in the repository documents [Architecture](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/docs/wiki/architecture.md), [App Technology Matrix](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/docs/wiki/app-technology-matrix.md), and [Safety](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.1/docs/wiki/safety.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/architecture-en-dark.png">
  <img alt="Architecture: DSH connects to the MCP server mcp/server.mjs over stdio through the official MCP bridge; web calls go to the browser lane mcp/browser.mjs and desktop calls go to the PowerShell desktop backend scripts/windows-uia.ps1; a separate takeover helper, scripts/windows-takeover.ps1, handles the banner, pointer, overlay and Esc." src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/architecture-en-light.png">
</picture>

## Entry points and work loop

In **DeepSeek Harness** (DSH), ToolRuntime calls the official MCP bridge, which runs `mcp/server.mjs` over `stdio` under Node (or Electron with `ELECTRON_RUN_AS_NODE`). Outside DSH, Windows AI clients including Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, and Qoder (22 built-in presets, plus any MCP client) connect directly to `wcu-mcp` / `mcp/server.mjs` over local `stdio`. The runtime ships with zero third-party npm dependencies, exposes 26 / 12 / 1 tools by loading preset, and validates every call against the exact schemas advertised by `tools/list`.

Each step follows four stages:

1. **Look**: read windows, tabs, control trees, or page outlines, using OCR or cropped screenshots when needed.
2. **Locate**: identify the target button, input field, or web element.
3. **Act**: dispatch through quiet background channels first (`isQuietCall` in `mcp/catalog.mjs`), borrowing foreground mouse/keyboard input only when required.
4. **Confirm**: verify the result via `observeAfter` (`none` / `delta` / `outline`), 13-kind `expectEffect`, or `wait_for`.

From v0.7.0, both desktop and browser actions return unified four-state `v7` outcomes (`confirmed`, `unconfirmed`, `pending`, `rejected`): dispatching input alone never proves business completion without follow-up observation or state assertions.

## Components

| Component | Code | What it does |
|---|---|---|
| Plugin adapter | `mcp/dsh-plugin.mjs` | Connects to DSH: syncs global/per-chat settings, enforces DSH `0.3.0-rc.3` engine mutual exclusion, pushes overlay/card updates, handles approvals and `RoleKV` compaction |
| Settings page and chat UI | `client/src/main.js` → built into `mcp/client.js` | DSH settings page (monochrome outline repo sidebar icon, persistent **Service status** bar, 2×2 illustrated Main switches, **Work mode and tools** section, soft-blue title-bar **Update** menu, **Configure other AI clients** card), hideable neutral composer button, Connection diagnostics, task list, handoff cards, and Replay Report export |
| MCP server | `mcp/server.mjs` | Exposes and validates all 26 MCP tools, lazily loads browser, vision, workflow, recipe, artifact bridge, and safety modules |
| Standalone settings & harness CLI | `mcp/settings-web.mjs`, `mcp/settings-web-ui.mjs`, `mcp/standalone-settings.mjs`, `wcu-install` CLI | On-demand `127.0.0.1` `wcu-settings web` UI (with **Environment check**), per-harness storage, and bundled `wcu-install` (22 built-in presets plus any MCP client, strictly dormant by default) |
| Browser lane & multi-session scheduler | `mcp/browser.mjs`, `mcp/browser-firefox-extension.mjs`, `mcp/extension-broker.mjs`, `mcp/activity.mjs`, `mcp/browser-bidi.mjs` | Extension Native Messaging / Named Pipe Broker, lazy-loaded Firefox WebExtension transport (`transport: "webext"`), CDP dedicated/portable browsers, experimental headless Firefox BiDi, and multi-conversation tab concurrency |
| Desktop backend | `scripts/windows-uia.ps1`, `scripts/windows-clipboard.cs`, `scripts/native/wcu-ocr-netfx.dll` | Persistent PowerShell backend serializing UIA / MSAA / COM / Qt reads, input, capture, Raw BGRA WinRT OCR, and clipboard protection |
| Takeover helper | `scripts/windows-takeover.ps1`, `scripts/windows-takeover.cs` | Separate process rendering the compact takeover capsule, softer edge glow, pointer, and progress overlay while listening directly for `Esc` and `Pause` |
| Browser extension & native host | `extension/`, `extension-firefox/`, `extension-host/`, `scripts/harden-named-pipe.ps1` | **Computer Use Win Browser Connector `0.2.0`** (Edge live, Firefox 142+ MV3 `computer-use-win@computeruse.win` live on Mozilla AMO, Chrome in review / `0.1.2` served), plus C# native host, Node fallback, and elevated named pipe ACE helper |
| Local icon detection | `scripts/visual-controls.py`, `scripts/vision-parser.py`, `scripts/vision_glyphs.py` | Optional Python worker matching Windows font outlines (including Win11 `SegoeIcons.ttf`) and OmniParser icons |

## Desktop observation and execution (UIA / MSAA / COM / Qt)

- **Structured trees and compaction**: UIA reads use cached properties with node/depth/time caps, filter `DWMWA_CLOAKED` cloaked windows, and probe elevated UIPI windows (`ELEVATED_TARGET_DENIED`), secure desktops (`WCU_SECURE_DESKTOP_BLOCKED`), and modal blockers (`WCU_TARGET_MODAL_BLOCKED`) pre-dispatch. `detailLevel: "outline"` combines linear O(N) pruning, bilingual `focusQuery`, unchanged static-chrome folding, lossless `@repeat(N)` homogeneous-sibling folding, and `scope: "web_content"`.
- **Windows 11, Office/WPS, and Qt coverage**:
  - Win11 multi-tab Notepad and File Explorer expose active `tabs[]`, XAML breadcrumb `folderPath`, `ScrollPattern` virtualized search, and `F2` inline rename; hidden-desktop launches capture Win11 MSIX / multi-process child windows (such as `notepad.exe`).
  - Microsoft Office and WPS Office (`KET`/`KWPS`/`KWPP`) support bounded (`<= 350 ms`) read-only COM structural outlines, Office Backstage `F12` Save As, and Protected View handling; `#32770` Open/Save As and WPS `KFileDialog` / `Qt5QWindowIcon` controls are pinned to `snapshot.nativeDialog`.
  - WeChat 4.0 (`Weixin.exe`) and WPS wake Qt accessibility via `WM_GETOBJECT`; empty UIA trees fall back to password-gated `LegacyIAccessible` (MSAA).
- **Capture, Raw BGRA OCR, and pixel coordinate grid**:
  - WinRT OCR reads Raw BGRA buffers directly (`RecognizeRawBgra`, 8-entry / 15 s LRU cache) without PNG round-trips; bounded `includeStructuredExcerpt` (`<= 500 ms`) extracts UIA tables (up to 40 rows) and File Explorer metadata.
  - Capture supports lossless `clip` + `zoom` (1–4×), `screenshot(elementId, zoom, padding)`, Set-of-Mark (`[1]..[60]`), PNG Filter Type 1 (Sub), exact frame-hash deduplication (`skipIfUnchanged` with 64-bit `dHash`), and local ROI pixel diffs. For pure-bitmap windows (VMware, Hyper-V, VirtualBox, RDP, VNC) and browsers, opt-in **`grid: "coords"`** (`#165`) overlays a pixel-coordinate ruler grid supporting multi-monitor negative coordinates while skipping password fields and keeping OCR clean.
- **Clipboard protection and takeover overlay**: `scripts/windows-clipboard.cs` uses 6-attempt backoff locking, multi-format snapshot/restore (1 MB/format, 16 MB bitmap, 24 MB total caps), and two-phase `Win+V` / cloud-clipboard exclusions. `scripts/windows-takeover.cs` provides 2K/4K DPI scaling, a live header action brief, `laneMode` badges, a shared compact takeover capsule and softer edge glow across all harnesses, non-activating `Pause` / 300 ms hover soft pause, and 6 Chinese IME candidate-window guards.

## Browser lane and Browser Connector `0.2.0`

- **Transport backends**: `mcp/browser.mjs` speaks CDP over `--remote-debugging-pipe` for dedicated, WSL2 Linux, and portable Chrome++ (`#159`) browsers, WebSocket for shared/remote-debugging browsers, and HMAC-authenticated current-user Windows Named Pipes for **Computer Use Win Browser Connector** (`extension-host/browser-host.cs` default C# host with automatic `host.mjs` fallback under Win11 Smart App Control, 1 MiB outbound guard, and chunked large-frame reads; from v0.7.1, elevated primary pipes append only the minimal current-user client read/write ACE `0x0012019B` via `scripts/harden-named-pipe.ps1`, excluding instance creation/`DELETE`/`WRITE_DAC`/`WRITE_OWNER` and never granting `Everyone`/`Anonymous` write, while non-elevated servers short-circuit, `#187`/`#188`). Firefox 142+ MV3 connects via lazy-loaded `mcp/browser-firefox-extension.mjs` (`transport: "webext"`), registering `com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts` with custom `firefox.exe` detection and read-only profile `extensions.json` checks (`#186`). `mcp/browser-bidi.mjs` and `mcp/browser-bidi-dom.mjs` (with the `<output>` role fix) implement the experimental headless Firefox WebDriver BiDi lane.
- **Extension store status and Firefox scope**: **Computer Use Win Browser Connector `0.2.0`** is live on Microsoft Edge Add-ons and [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (Firefox 142+ MV3, Gecko ID `computer-use-win@computeruse.win`; also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) for persistent offline install, while unsigned ZIP / `about:debugging` is for temporary debugging only), and in review on Chrome Web Store (`0.1.2` currently served until approved). On Firefox, the sidebar ships 3 tabs (**Live Tasks / Library / Access & Diagnostics**; demo recording hidden), declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` disclosures, and reports `trustedClick: false` for synthetic WebExtension events. Existing Chrome `0.1.2` installations stay compatible for basic single-client control, returning `EXTENSION_UPGRADE_REQUIRED` when multi-client Broker reuse is attempted and `BROWSER_EXTENSION_UPGRADE_REQUIRED` on `browser_borrow` / `browser_return`.
- **Multi-client Broker and Level-4 PageOps**: `mcp/extension-broker.mjs` runs a Windows Named Pipe Primary/Secondary Broker isolating tab leases across concurrent DSH chats and standalone AI Harnesses (with `secondaryOnly` failover and per-session read-only color badges). Extension `0.2.0` bundles **Level-4 PageOps** (`(tabId, docVersion)` isolated-world cache, ProseMirror/Slate/Lexical/Feishu async paste, allowlisted `pasteHtml`, Cascader/virtual-select helpers, sticky-header rescue), `#178` in-memory same-origin session grants (up to 30 min, never granting close rights on user tabs), task-scoped tab borrowing (up to 20 open tabs), `chrome.storage.session` MV3 restart reconciliation, and a connection lock (`USER_CANCELED_LOCKED`) when browser control is stopped or **Cancel** is clicked in the debugging bar.
- **Multi-conversation concurrency (`mcp/activity.mjs`)**: interleaves browser actions across concurrent conversations with per-RPC turn ownership switching, a **15 s cross-conversation in-flight RPC wait queue** (not limited to same-tab calls; same-tab conflicts return `COMPUTER_USE_BUSY` immediately), hardware `Esc` queue wake/cancel, and passive `wait` early wakeup on `COMPUTER_USE_BUSY`.
- **Focused web modules**: `browser-frames.mjs` (4-concurrency OOPIF + Shadow DOM), `browser-outline.mjs` (same-document shell & `@repeat(N)` folding, same-origin `<iframe>` merging in `viewMode: "content"`), `browser-row-identity.mjs`, `browser-settle.mjs` (epoch-scoped settle exempting pre-existing SSE streams), `browser-errors.mjs` / `browser-diagnostics.mjs`, `locator-cache.mjs` (500-entry / 7-day fail-closed cache), read-only `batch.parallel: true`, and read-only multi-step `batch.collectObservations` (`<10 KiB` whole-response budget).

## Cross-lane synergy and safety modules

- **Artifact and snippet bridges (`mcp/artifact-bridge.mjs`)**: registers disk-verified browser downloads and desktop Save As outputs as strictly session-scoped `$artifact:<id>` tokens, enforcing second-pass TOCTOU identity and streaming full-file SHA-256 verification (up to **256 MiB**), root containment, MOTW inspection, and rejecting symlinks/junctions, hardlinks, NTFS ADS, OneDrive cloud placeholders, and **45** executable/script/macro extensions. Session-scoped `$snippet:snp_<8hex>` transfers up to 256 KiB of structured data bidirectionally while inheriting CaMeL taint. `tools` also provides `print_to_pdf` (separating physical printers as Class A from local PDF printers).
- **Native OS dialog relay (`mcp/os-dialog-relay.mjs`)**: classifies 5 browser-triggered native dialogs (`file_open`, `file_save`, `confirm_overwrite` including WPS Qt and WinUI 3, `external_protocol`, `print_dialog`), maintains a 120 s TTL focus mutex (`BROWSER_OS_DIALOG_OPEN`), supports `<15 ms` `inspect_native_dialog` and single-IPC `bridge_fill_and_confirm`, and enforces a path fence blocking **45** executable/macro extensions.
- **Loop circuit breakers, CaMeL taint, and BEAP rollback**:
  - `mcp/browser-loop-guard.mjs` and `mcp/cross-lane-guard.mjs` halt repeated zero-effect actions and Desktop ↔ Browser `A ↔ B` ping-pong (`BROWSER_LOOP_CIRCUIT_BREAKER`, `DESKTOP_LOOP_CIRCUIT_BREAKER`, `CROSS_LANE_LOOP_CIRCUIT_BREAKER`).
  - `mcp/camel-taint.mjs` and `mcp/policy.mjs` maintain the session-/turn-scoped cross-origin, multi-hop, and external desktop OCR `taintLedger` (`WCU_TAINT_ESCALATION_APPROVAL`, `WCU_CONFIDENTIAL_PUBLIC_SINK_APPROVAL`), persistent memory write approval (`WCU_MEMORY_WRITE_APPROVAL`), unconditional secret-egress checks, and desktop `hardGate` rules enforced even under Full Access; `mcp/invisible-text-guard.mjs` strips Plane-14 Unicode Tags, RLO bidi spoofing, and hidden text / IPI.
  - `mcp/state-graph.mjs` enforces BEAP `<= 5`-step rollback (`BACKTRACK_LIMIT_EXCEEDED`) and halts at irreversible write edges (`BACKTRACK_IRREVERSIBLE_BARRIER`).
- **Handoffs, v2 workflows, site recipes, and replay reports**: `mcp/handoff-store.mjs` detaches human waits from 90 s tool timeouts and enforces `resuming_verify` after resume; `selector-bundle.mjs`, `workflow-healing.mjs`, `workflow-recorder.mjs`, and `workflow-http.mjs` power v2 workflows with controlled read-only self-healing (capped at 3 heals/run; write/risky steps forbid self-healing); `mcp/recipe-store.mjs` loads script-free JSON site recipes; `mcp/turn-report.mjs` generates zero-external-URL, strict-CSP offline HTML Replay Reports.

## Multi-harness isolation, DSH `0.3.0-rc.3` mutual exclusion, and performance

- **Multi-harness isolation (`#179`)**: `mcp/harness-brand.mjs` and `mcp/data-paths.mjs` separate launch mode (`dsh_host` vs. `standalone`), storage namespace (`WCU_HARNESS_ID`, local-drive `WCU_DATA_DIR`, Node + PowerShell private NTFS ACL verification), and display-only `clientInfo` overlay branding. Standalone instances use `mcp/standalone-settings.mjs` and `wcu-settings web` (`mcp/settings-web-ui.mjs`), with per-instance stopping (physical `Esc` remains global). The `wcu-install` CLI (22 built-in presets plus any MCP client) and Antigravity templates ship inside the single `dsh-computer-use-win` package and stay **strictly dormant by default** (zero loading, probing, or external writes until explicitly invoked).
- **DSH `0.3.0-rc.3` mutual exclusion and composer controls (`#168`, `#190`, `#191`)**: `mcp/session-tools.mjs` and `mcp/usage-history.mjs` detect DSH's built-in `cuaEnabled` service. In v0.7.1, the composer entry is a neutral hideable button (**Hide composer button…** in its menu, restorable under **Settings → Computer Use → Main switches → Show control button in chat** without changing permissions or engine selection), split into **Show control button in chat** and **New chat** (**Last used** default with one-time upgrade migration, or **Always off**). Each chat activates **one engine only** (**CUWin Plugin** vs. **DSH Official**): choosing **CUWin Plugin** hides official `cua_run_code`/`cua` tools and strips the ~16.5 KB `computer-use:dsh-cua` prompt via `tools.guard` and `system-prompt/assemble` without editing official settings; choosing **DSH Official** pauses and hides all plugin tools, prompts, and recall while remembering the prior lane combination. **`WCU_ENGINE_BUSY`** blocks only **overlapping cross-engine tool calls within the same chat session** while a call from the previous engine is still running; it does not lock the entire turn or block clicking the UI toggle.
- **Compaction and cold start**: DSH host compaction uses 3-tier `RoleKV` (`keepEvidence = 6`, `<= 560`-char non-sensitive digests, quantized `stride = 6` temporary screenshot folding—cutting 20-step prefix mutations from 17 to 3). A 4-gate idle soft-hibernation controller (`#121`) reclaims idle UIA workers without closing tabs or unregistering MCP tools. Fixed tool context is ~30%+ smaller, and splitting zero-dependency leaf modules plus caching KnownFolders and `learned-index` lowers median cold load to ~**36 ms** (`dsh-plugin.mjs`) and ~**59 ms** (`server.mjs`).

## Code map

| Folder | Contents |
|---|---|
| `mcp/` | Node side: MCP server (`wcu-mcp`), DSH adapter, browser lane (including lazy-loaded `browser-firefox-extension.mjs`) & Broker, multi-conversation scheduler, artifact bridge, dialog relay, taint & policy, state graph, workflows, recipes, handoffs, Connection diagnostics (`doctor.mjs`), standalone settings & web UI (`wcu-settings`, with Environment check), offline Replay Reports, plus dormant-by-default multi-harness installer & templates (`wcu-install`) |
| `scripts/` | PowerShell desktop backend, takeover helper, C# sources for clipboard/OCR/native DLLs, elevated named pipe ACE helper (`harden-named-pipe.ps1`), Firefox extension verifier (`build-firefox-extension.mjs`), VM backends (Hyper-V, Windows Sandbox, VirtualBox), vision worker, private ACL SID check script |
| `client/` | DSH settings page and chat UI source (`src/`) and symmetric 1,294-key ZH/EN locale strings (`strings/`) |
| `extension/` | Chrome/Edge **Computer Use Win Browser Connector** extension (Manifest V3, 4-tab sidebar, Level-4 PageOps) |
| `extension-firefox/` | Firefox 142+ **Computer Use Win Browser Connector `0.2.0`** (Manifest V3, Gecko ID `computer-use-win@computeruse.win`, 3-tab sidebar without demo recording, `browsingActivity` / `websiteContent` / optional `bookmarksInfo` disclosures) |
| `extension-host/` | Native connector program (default C# `browser-host.cs` and Node fallback `host.mjs`) |
| `recipes/` | Built-in declarative pure-JSON public site recipe manifests |
| `docs/` | Settings, browser, multi-harness, tool context measurements (`tool-context-sizes.json`), and `docs/wiki/` technical docs |
| `test/` | 291 isolated regression suites, DSH host fixtures, and shard planner `test/ci-shards.mjs` |
| `assets/` | Screenshots, market cards, and diagram generator `assets/diagrams/render.mjs` |

Key modules:

| File | What it does |
|---|---|
| `mcp/catalog.mjs` | 26-tool catalog, loading presets, and `isQuietCall` classification |
| `mcp/activity.mjs` | Multi-conversation browser tab concurrency and 15 s cross-conversation in-flight RPC wait queue |
| `mcp/extension-broker.mjs` | Windows Named Pipe Primary/Secondary multi-client extension Broker (appending minimal current-user client ACE `0x0012019B` on elevated primary pipes) |
| `mcp/browser-firefox-extension.mjs` | Lazy-loaded Firefox 142+ MV3 WebExtension browser driver (`transport: "webext"`) |
| `mcp/artifact-bridge.mjs` | Session-scoped `$artifact:<id>` bridge (256 MiB SHA-256, 45 blocked extensions) and bidirectional `$snippet:` |
| `mcp/os-dialog-relay.mjs` | 5-class native OS dialog relay (`#32770` etc.), 120 s focus mutex, and path fence |
| `mcp/camel-taint.mjs`, `mcp/policy.mjs` | CaMeL cross-origin/multi-hop & desktop OCR taint ledger, memory firewall, and Full Access `hardGate` |
| `mcp/state-graph.mjs` | BEAP `<= 5`-step rollback state graph and irreversible-write barrier |
| `mcp/handoff-store.mjs` | Timeout-detached human handoff state machine and `resuming_verify` gate |
| `mcp/session-tools.mjs`, `mcp/usage-history.mjs` | DSH `0.3.0-rc.3` engine mutual exclusion, `WCU_ENGINE_BUSY` guard, and local usage history probe |
| `mcp/doctor.mjs`, `mcp/redact-core.mjs` | 4-check read-only Connection diagnostics (**Desktop service & permissions**, **Local extension connection**, **Browser extension connection**, **Tab status**; Layer 2 retains boolean elevation status and redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED`), 8 fix actions, WSL2 diagnostics, and `#180` SID redaction |
| `mcp/standalone-settings.mjs`, `mcp/settings-web-ui.mjs` | File-locked standalone settings store and `wcu-settings web` local UI (with Environment check) |
| `mcp/recipe-store.mjs`, `mcp/workflow-healing.mjs`, `mcp/turn-report.mjs` | Pure-JSON site recipes, controlled v2 workflow self-healing, and single-file offline HTML Replay Reports |

## Related pages

[Development Guide](Development-Guide) · [Tools Reference](Tools-Reference) · [Safety and Privacy](Safety-and-Privacy)
