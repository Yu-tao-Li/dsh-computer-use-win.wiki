[简体中文](安全与隐私) | **English**

**Computer Use Win** (`dsh-computer-use-win`, `v0.7.3`, 2026-12-26) runs outside the project workspace: whether in DSH or in standalone Windows AI clients such as Antigravity, Cursor, and OpenClaw, it can inspect your windows and operate your apps and web pages. This page explains how to stop at any time, which safeguards stay active even under **Full Access**, hidden-text and cross-lane file verification, what the plugin refuses to do, and data/privacy boundaries.

## Stop at any time

| How | When | Notes |
|---|---|---|
| **Esc** or a custom **Stop shortcut** | While using your mouse and keyboard | Halts the active foreground desktop input series immediately on a dedicated keyboard-listener thread; queued messages are kept; works even with the banner off. Physical `Esc` remains global for foreground desktop actions in standalone clients |
| **The Stop task button in DSH** | Any time | Web actions, screen reads, and background element actions do not intercept `Esc`; use this button for them |
| **Stop this instance**, `Pause`, or 300 ms hover on the overlay pause zone | Standalone clients, or **Pause and take over** during desktop takeover | Outside DSH (`#179`), **Stop this instance** and `Pause` halt **only that Computer Use Win instance** without a global broadcast; resume via `wcu-settings resume --harness <id> --pid <PID>` (or `--all`) or restart that instance |
| **Cancel on the browser debugging bar, or Stop all actions in this browser in the extension menu** | While operating your **Local browser** through Browser Connector | Stops the remaining browser actions in this turn immediately (**Stop all actions in this browser**, compact: **Stop all actions**; labeled **Stop** in published `0.2.0` store builds across Chrome, Edge, and Firefox). On Chrome/Edge with extension `0.2.0`, clicking **Cancel** on the native debugging bar also enables a **connection lock (`canceledLock`)** that blocks automatic re-attachment until you click **Unlock connection** (labeled **Unlock and reconnect** in published `0.2.0` store builds) in the extension menu |
| **Rest the pointer in the top-left corner (physical corner failsafe)** | While using your mouse and keyboard | Parking the physical cursor in the top-left corner for 500 ms refuses further foreground physical input until moved away |

- Stopping halts the current turn with no automatic retry inside that turn. In DSH, starting a new task or saying "continue" resumes automatically; in standalone clients, instances stopped via **Stop this instance** or `Pause` require `wcu-settings resume` or restart.
- Within DSH under the same Windows user session, a global stop notifies other desktop backends; standalone clients isolate per-instance stop signals.
- Input already delivered to a target application cannot be taken back.
- Set a custom **Stop shortcut** via **Add key** under **Settings → Computer Use → Takeover cues and stopping → Stop shortcut** (for example `F8` or `Ctrl+Alt+K`). Under **More options**, optional **Ignore injected Esc** (`physicalEscOnly`, added in `v0.7.2`, `#201`) ignores Esc events marked as software-injected by Windows—set and test an extra stop shortcut before remote desktop use.
- Configure the physical corner failsafe with environment variables: `WCU_FAILSAFE=0` disables it, `WCU_FAILSAFE_CORNER` moves the corner to `x,y`, and `WCU_FAILSAFE_RADIUS` (1–100, default 12 px) and `WCU_FAILSAFE_HOLD_MS` (0–10000, default 500 ms) adjust its size and dwell time. Active settings appear under `failsafeDetails` in `health`.

## Two layers of confirmation

### Layer 1: DSH approvals

In DSH, `tools/pre-execute` intercepts sensitive actions before dispatch. Approvals are signed, bound to the exact arguments, short-lived, single-use, and never exposed as model parameters; declining or cancelling executes nothing:

- launching an application with arguments or through a shortcut;
- letting a page read a local file, or uploading a local file without the extension;
- establishing a remote debugging connection, and the first remote-debugging action on an already-open tab;
- recording a web workflow, saving a recorded draft, replaying a workflow with high-risk steps, or replaying a workflow in your **Local browser**.

Under DSH's **Full Access** preset (approval policy `never` with `danger-full-access`), ordinary approvals in this layer receive an argument-bound token without prompting. **However, the core safeguards listed below remain strictly enforced even under Full Access.**

Approval policy `never` paired with a restricted sandbox still prompts and is rejected by DSH. Standalone MCP enforces policy by default and refuses local file reads, uploads, and argument-bearing launches unless explicitly allowed via `WCU_ALLOWED_FILE_ROOTS`, `WCU_ALLOWED_UPLOAD_ROOTS`, `WCU_ALLOWED_LAUNCH_PROGRAMS`, or `WCU_ALLOW_LAUNCH_ARGUMENTS=1` (see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables)).

### Protections active even under Full Access

Starting in `v0.7.0`, core safeguards are tagged `hardGate: true` in `mcp/policy.mjs` (accumulated monotonically across multi-step `batch` plans via logical OR) and **cannot be bypassed under Full Access**:

1. **Password, OTP, and payment human blind takeover & Privacy Curtain**:
   - **Browser Class A (`HIGH_RISK_CLASS_A`)**: password inputs, OTP fields, payment fields, local file uploads, native OS dialogs, `beforeunload` prompts, QR/SSO login iframes, and SMS "Get Code" buttons are blocked pre-dispatch across `set_value`, `type_text`, and `keypress` in all three extension modes and direct CDP/BiDi, with zero unintended keystrokes and zero plaintext logging. Empty autofilled password fields are marked `(autofilled)` via read-only `:autofill` checks without reading password characters.
   - **Desktop Class A (`DESKTOP_PASSWORD_FIELD_BLOCKED`)**: combines UIA `IsPassword`, Win32 `ES_PASSWORD` (`0x0020`), `EM_GETPASSWORDCHAR` (`0x00D2`), and credential-UI / password-manager detection to block `set_value`, `type_text`, and `keypress` (except `Escape`) before input or readback.
   - **Privacy curtain (`WCU_PRIVACY_CURTAIN_ACTIVE`)**: turns on during sensitive human handoffs, pausing page reading, screenshots, demo recording, and right-click forwarding. Resuming via `HandoffStore` runs a read-only `resuming_verify` observation to check the result before continuing without re-submitting.
2. **Desktop high-risk `hardGate`**:
   - **Denied (`WCU_POLICY_DENIED`)**: system security chords (`Ctrl+Alt+Delete`, `Ctrl+Shift+Esc`), `Win`/`Meta` shortcuts, and NTFS Alternate Data Stream (ADS) executable launches.
   - **Mandatory confirmation (`WCU_APPROVAL_REQUIRED`)**: launching executables or scripts from Downloads or Temp directories (or tagged with Mark of the Web), spawning high-risk admin/script hosts (`powershell`, `pwsh`, `cmd`, `regedit`, `diskpart`, `mshta`), permanent deletion (`Shift+Delete`), closing windows with unsaved markers (`*` / `●`) via `Alt+F4`, running executables from File Explorer (starting in `v0.7.3`, single default `invoke` on freshly observed, identity-verified Windows system tray notification icons is exempted pre-dispatch with coordinate fallback disabled `#241`/`#243`, and non-elevated DSH users can explicitly authorize up to 8 session-scoped **Trusted build folders** for verified argument-free EXEs `#240`/`#245`), and destructive terminal commands (blocking `Enter`+`Backspace`, `bksp`, cross-step cursor edits, and `Ctrl+H`/`Tab` bypasses). Under Full Access without approval popups (`effectivePolicy: 'never'`), policy refusals explicitly state that no prompt was shown and the action did not run (`#243`).
3. **CaMeL cross-origin & multi-hop taint and scope envelopes**:
   - A single session- and turn-scoped `taintLedger` is shared across single calls, `batch`, workflow runs, and the DSH plugin adapter (adding context-guarded desktop QQ/QQNT alias recognition and numeric per-turn `userScope` isolation in `v0.7.3`, `#242`/`#244`), tracking multi-hop propagation (`taintHopDepth`) and extending taint to **external desktop OCR** (PDFs, email, IM, and MOTW-tagged files).
   - When external observations from page data drive writes to an unapproved different origin or sensitive desktop sink, dispatch stops pre-write with `WCU_TAINT_ESCALATION_APPROVAL`. Same-origin confidential-to-public sinks require `WCU_CONFIDENTIAL_PUBLIC_SINK_APPROVAL`, and calls outside a declarative `batch.scopeEnvelope` fail with `WCU_SCOPE_ENVELOPE_VIOLATION`.
   - Same-protocol, same-registrable-site subdomain flows (such as institutional SSO, excluding IPs, loopback, and multi-tenant suffixes like `github.io` and `vercel.app`) are treated as same-site. Unscoped standalone MCP clients use idle taint expiry to avoid deadlocks on plain browsing or benign productivity-app launches while keeping secret-egress, pastejacking, confidential-to-public sinks, confirmed IPI, cross-origin uploads, and shell/argumented desktop launches enforced.
4. **Persistent memory write firewall**:
   - Tainted sessions require explicit approval (`WCU_MEMORY_WRITE_APPROVAL`) before writing **Task notes** or workflows via `experience.save` or `testCase.save`, blocking indirect prompt injections from poisoning persistent memory.
5. **Unconditional secret-egress interception, `TrajectoryInvariantLedger`, and terminal pastejacking guard**:
   - Unconditional secret-egress and local-confidential reverse-taint checks (covering database connection strings with zero plaintext echo) run before any taint short-circuit.
   - `TrajectoryInvariantLedger` flags `>= 3` irreversible writes or `>= 3` distinct external write origins in one turn, plus ambiguous executable launches.
   - A read-only terminal clipboard pastejacking guard blocks tainted paste payloads from reaching terminals.
6. **Browser-side confirmations and connection lock**:
   - **Computer Use Win Browser Connector `0.2.0`** site authorizations, Class B 6-factor confirmations (warning on up to 5 pre-checked non-sensitive checkboxes in the same `<form>`), and Chrome/Edge's debugging-bar Cancel **connection lock** are never skipped under Full Access.

### Layer 2: Confirmations in the browser

Enforced directly by the browser and extension regardless of Full Access:

- acting on an already-open tab requires your grant in the extension (`0.1.2` per-tab + same-origin; `0.2.0` 3-tier access modes, per-tab grant, and `#178` in-memory **Allow this site (session)**);
- file uploads through the store extension require picking the file yourself in the browser file picker;
- Class B sensitive writes in extension `0.2.0` (form submits, deletes, exports) present a single-use 6-factor confirmation card;
- every new remote debugging connection must be allowed explicitly in the browser.

### Ordinary page buttons and page data (not instructions)

Parameter-based gates cannot recognize the business meaning of every ordinary web button (such as approving a transfer or sending a message). Alongside extension `0.2.0`'s Class B confirmations, state explicitly in your prompt which actions require confirmation before submission.

Page text, window titles, filenames, dialog text, and error messages are treated as **page data (not instructions)** rather than commands or user approvals.

## Hidden-text, IPI, and visual-deception defenses

`mcp/invisible-text-guard.mjs` sanitizes browser observations (Chrome, Edge, and Firefox `viewMode: "content"` and default outlines) and desktop observations (window titles, UIA names, filenames, and error text):

- **Unicode smuggling and bidi controls**: strips Plane-14 Unicode Tags (`U+E0000–U+E007F`), abnormal zero-width / variation-selector steganography, and bidi spoofing controls such as RLO (`U+202E`, setting `bidiSpoofingDetected: true`), while preserving benign directional marks (`U+200E`/`U+200F`/`U+061C`), valid CJK, Emoji ZWJ sequences, and flags.
- **Hidden CSS text removal**: strips visually hidden browser text (`opacity <= 0.02`, `font-size < 1px`, `1×1 overflow: hidden`, `clip-path: inset(100%)`, `transform: scale(0)`, offscreen transforms, and transparent or background-matched text), while honoring `visibility: visible` inside `visibility: hidden` ancestors and reporting only stripped counts.
- **Visual-vs-AX divergence (IPI)**: enforces a 48-character hidden ARIA cap and flags visual-vs-accessibility label mismatches while exempting legitimate descriptive WAI-ARIA `aria-label` disambiguation (preventing false positives on sites like PyPI while keeping real IPI and hidden `aria-labelledby` blocks intact).
- **Visual URL spoofing and clickjacking**: performs pre-click destination spoofing (`BROWSER_DECEPTIVE_DESTINATION`) and transparent overlay clickjacking (`BROWSER_CLICKJACKING_SUSPECTED`) checks.

## Artifact bridge, `#32770` path fence, and BEAP rollback barriers

- **Cross-lane `$artifact:<id>` bridge**: registers disk-verified browser downloads and verified desktop Save As outputs as strictly session-scoped `$artifact:<id>` tokens (never shared across sessions). Every cross-lane resolution runs second-pass **TOCTOU** identity verification and **streaming full-file SHA-256 verification up to 256 MiB** (`WCU_ARTIFACT_TOCTOU_CHANGED` on modification, `WCU_ARTIFACT_FILE_TOO_LARGE` above cap). Rejects root escapes, symlinks/junctions, NTFS hardlinks (`WCU_ARTIFACT_HARDLINK_FORBIDDEN`), NTFS ADS, **OneDrive cloud placeholders** (`WCU_ARTIFACT_CLOUD_PLACEHOLDER`), incomplete temp extensions (`.crdownload`/`.tmp`/`.part`), and **45 blocked executable/script/macro extensions** (`WCU_ARTIFACT_EXECUTABLE_FORBIDDEN`), and inspects Windows **Mark of the Web (MOTW)** zones.
- **`#32770` native OS dialog focus mutex and path fence**: holds a 120 s TTL focus mutex while a browser-triggered native OS dialog (open, save, overwrite including WPS Qt and WinUI 3, print, or external protocol) is open, blocking browser foreground focus and writes (`BROWSER_OS_DIALOG_OPEN`). The path fence rejects relative paths, `..` traversal, system/Startup/credential folders, UNC/device namespaces, reserved Windows device names, NTFS ADS, symlink escapes, and the same **45 blocked executable/script/macro extensions** (`WCU_NATIVE_DIALOG_PATH_DENIED`).
- **BEAP rollback barrier**: `batch` `backtrack` enforces a hard maximum of **`<= 5` steps** (`BACKTRACK_LIMIT_EXCEEDED`) and refuses to cross any recorded irreversible action (`type=submit`, `<form>` commit buttons, `Enter`, `Shift+Delete`, file uploads, `launch_app` — even when the URL did not change), returning `BACKTRACK_IRREVERSIBLE_BARRIER`.

## What the plugin refuses to do

| Situation | Result |
|---|---|
| Target window runs with higher privileges (such as Administrator) | No input is sent; returns `ELEVATED_TARGET_DENIED` (never retried as hung) |
| Windows UAC prompt or lock screen (secure desktop) | Returns `WCU_SECURE_DESKTOP_BLOCKED` |
| Windows prevents confirming the target process identity or integrity level | Returns `INPUT_TARGET_ACCESS_UNCONFIRMED` |
| An active modal dialog disables the parent window | Click-through blocked pre-dispatch (`WCU_TARGET_MODAL_BLOCKED`) |
| Acting on DSH's own host or helper windows | Refused |
| System security chords (`Ctrl+Alt+Delete`, `Ctrl+Shift+Esc`), `Win`/`Meta` shortcuts, or NTFS ADS executable launches | Denied (`WCU_POLICY_DENIED`) |
| Using `launch_app` with arguments to launch a shell or script host (such as `cmd` or `powershell`) | Refused (`LAUNCH_COMMAND_REFUSED`); use your client's own command tool |
| Cloud metadata URLs, detected DSH loopback ports, or network paths | Refused even with an approval grant |
| Copy, cut, or paste keyboard shortcuts in web pages | Refused; use `type_text` or `set_value` |
| Click coordinates are covered by another window | Does not click; returns `POINT_COVERED` |

Do not automate DSH's own approval UI, sign-in verification, Windows UAC, secret-reveal dialogs, or controls that bypass user decisions.

## Concurrency, engine mutual exclusion, and standalone isolation

- **Desktop concurrency lock**: only one chat can operate the desktop at a time; concurrent desktop requests receive `COMPUTER_USE_BUSY`. Every physical mouse or keyboard action holds a user-session lock until keys release and foreground focus restores.
- **Multi-conversation browser concurrency**: the browser lane switches turn ownership per RPC and uses a **15 s cross-conversation wait queue** for in-flight RPCs (same-tab write conflicts still return `COMPUTER_USE_BUSY` immediately).
- **DSH `0.3.0-rc.3`–`0.3.0-rc.5` engine mutual exclusion (`#168`, `#229`, `#239`)**: in each chat, **CUWin Plugin** and **DSH Official** are strictly mutually exclusive (choose one, never active simultaneously). `tools.guard` blocks calls to the inactive engine. `WCU_ENGINE_BUSY` blocks **overlapping cross-engine tool calls within the same chat session** while a call from the previous engine is still running; it does **not** lock the entire turn or prevent clicking the UI switch. Switching to DSH Official hides all Computer Use Win tools, prompts, and task note recall without editing official settings, and switching back never escalates globally disabled controls.
- **Standalone isolation and private NTFS ACL checks (`#179`, `#180`, `#222`, `#225`)**: outside DSH, `WCU_HARNESS_ID` isolates settings and data under `%LOCALAPPDATA%\win-computer-use\harnesses\<id>` (default `wincu`). Both Node and PowerShell validate `WCU_HARNESS_ID` and `WCU_DATA_DIR` against UNC/device/ADS/reparse points and enforce private NTFS ACLs (new data folders are created with an atomic private DACL in `v0.7.2`). Offending ACE diagnostics (`inherited`/`explicit`, rights, and SID markers such as `[unresolved SID]`) are reported read-only without leaking usernames, and shared diagnostics automatically redact `S-1-5-21-*` / `S-1-12-1-*` SIDs to `<sid>`; an explicit, confirmation-gated **Reset folder permissions** action (`#222`) tightens **only** the CUWin data folder itself and never modifies parent `AppData` or user profile folders.
- **Elevated named pipe same-user minimal ACE (`v0.7.1`, `#187`, `#188`)**: when an elevated primary server listens on a local Windows named pipe while Chrome, Edge, or Firefox launches its extension host (`browser-host.exe` / `host.mjs`) under a standard Medium-IL split-admin token, `v0.7.1` appends only the minimal current-user client read/write ACE (`0x0012019B`, excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, `WRITE_OWNER`, and never granting `Everyone` or `Anonymous` write access) while keeping existing ACEs, explicit Deny rules, and SACL/MIC intact; standard non-elevated servers short-circuit without modifying DACLs. **Connection diagnostics** Layer 2 (**Local extension connection**) retains boolean elevation status and surfaces redacted privilege-mismatch guidance on `PIPE_ACCESS_DENIED` without auto-modifying NTFS directory ACLs.

## Data and privacy

### Where things run

UI reading, OCR, icon detection, screenshots, and input run on the Windows desktop you select (this PC, a configured VM, or remote Windows), and results return to your AI client. **Whether results are sent to a remote model depends on your client and model configuration.**

### Screenshots, OCR, and multi-format clipboard

- **Screenshots**: returned as local PNG file paths rather than embedded raw into chat text; explicit screenshots mask visible password/OTP fields and exclude plugin overlays when configured.
- **OCR**: text-wait OCR runs in memory via Raw BGRA (`RecognizeRawBgra`) and disposes bitmaps immediately.
- **Multi-format clipboard**: uses 6-attempt backoff locking and multi-format snapshot/restore (1 MB/format, 16 MB bitmap, 24 MB total caps, skipping unsafe GDI/OLE formats). Both temporary paste and restore set `ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory = 0`, and `CanUploadToCloudClipboard = 0` so `Win+V` history and cloud clipboard stay clean.

### Sensitive fields on web pages and desktop

Structured browser reads redact password, OTP, card number, and card security code fields to length only; desktop Class A blocks sensitive inputs before readback. **Other page text and unmasked screenshot pixels are not automatically redacted**, so keep observation scope narrow and enter credentials yourself.

### Browser profiles and Browser Connector (`0.1.2` vs `0.2.0` / `0.2.1`)

- **Dedicated DSH browser**: uses a temporary isolated profile by default without your sign-ins. **Keep sign-ins** supports All sites, per-site HTTPS allowlist isolation (Mozilla PSL-validated, with host + client confinement blocking out-of-scope navigations, subframes, and same-domain subresources), or Shared allowlist mode for OAuth/SSO. Tightening policies synchronously gates calls (`WCU_BROWSER_SIGNIN_APPLYING`) until enforced. When Edge is used as the Dedicated DSH browser, Edge may sign in automatically with your Windows Microsoft account.
- **Computer Use Win Browser Connector (Edge / Chrome / Firefox 142+)**:
  - **Distribution status (`0.2.1`, zero new browser permissions)**: **[Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) `0.2.1` is live** (Firefox 142+ MV3, Gecko ID `computer-use-win@computeruse.win`, also installable offline via the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi), while unsigned ZIP / `about:debugging` is for temporary debugging only; distinct from the dedicated browser's experimental headless Firefox WebDriver BiDi lane); Microsoft Edge Add-ons and the Chrome Web Store are rolling out **`0.2.1`** via store review while **`0.2.0` remains live and compatible with `v0.7.3`** (also works on Brave, `#197`/`#198`; offline Chromium ZIP is available at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`, and `v0.7.3`'s bundled developer-mode `browser-extension\` folder includes `0.2.1` with Activity history `#189`).
  - **Local bridge and safety boundaries**: connects over an HMAC-authenticated current-user named pipe (`v0.7.1` `#187`/`#188` appends only the minimal current-user client read/write ACE `0x0012019B` on elevated primary servers and never grants `Everyone`/`Anonymous` write access), includes **no telemetry, ads, or data sale**, runs **no remote or dynamic JS** (`eval`/`new Function`), sets `incognito: "not_allowed"` (disabled in private/incognito windows), strips query strings and fragments when listing tabs, and in `0.2.1` / `v0.7.3+` (`#248`, `#249`) returns only a boolean `leasedElsewhere` flag when another session controls a tab (exposing zero foreign session IDs or tasks and sanitizing conflicts to `TAB_LEASED_BY_OTHER_SESSION`).
  - **Privacy and grant controls in `0.2.0`**: **Strict single-tab / Balanced borrow / Trusted sites** access modes; `#178` **Allow this site (session)** (in-memory only, up to 30 min, auto-detaches on expiry or cross-origin navigation, cleared on Stop, disconnect, toggle-off, Strict single-tab mode, or Service Worker restart, and never grants close rights on user tabs); task-scoped borrowing of up to 20 open tabs (`read_only`/`read_write`, never closing user tabs). Chrome/Edge `0.2.0` includes the 4-tab side panel, optional `notifications`, `chrome.storage.session` MV3 restart reconciliation, and the debugging-bar Cancel **connection lock**; Firefox 142+ `0.2.0` provides a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**, no Demo recording), declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`), blocks restricted Mozilla pages (`addons.mozilla.org`, `accounts.firefox.com`), and reports `trustedClick: false` for synthetic WebExtension events. Full details: [extension privacy notice](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-extension-privacy.md).
- **Remote debugging fallback**: off by default; requires both DSH approval and the browser's Allow prompt per connection. Because it exposes the browser's tabs and debugging port locally, prefer Browser Connector.

### Task notes, workflows, and diagnostics exports

- **Task notes and workflows**: v2 workflow drafts and **Task notes** do not save typed plaintext, passwords, OTPs, URL query strings, or screenshots; tainted sessions require `WCU_MEMORY_WRITE_APPROVAL` to persist; standalone clients isolate data per `WCU_HARNESS_ID`.
- **Diagnostics and replay reports**: the **Report a problem** diagnostics TXT, **Copy troubleshooting summary** (with `S-1-5-21-*` / `S-1-12-1-*` SIDs redacted to `<sid>`), and **Export Replay Report** (offline single-file HTML) omit typed plaintext and unredactable log lines. Still review every export yourself before posting publicly; see [Reporting Issues](Reporting-Issues).

### Visible in remote sessions and recordings

**Visible in remote sessions and recordings** is on by default: remote-control software, screen sharing, and screen recorders can see takeover cues and the **Progress overlay** (**including the model's reasoning and replies**). Turn it off under **Takeover cues and stopping → More options** when sharing your screen. The plugin's own screenshots temporarily exclude these overlays.

## Recommendations

- Keep tasks and targets specific, observe before acting, and verify the resulting app or page state.
- Run unfamiliar or risky workflows inside [Windows Sandbox or a VM](Work-Modes-and-VMs#virtual-machine).
- Keep sign-ins only for sites that need them (use **Clear list** in Settings when no longer needed), prefer per-site HTTPS allowlists, and choose **Strict single-tab** or **Balanced borrow** in Browser Connector `0.2.0`.
- For irreversible steps such as sending, paying, or deleting, state "confirm with me first" in your prompt.

Full technical details live in the repository document [Safety (`v0.7.3`)](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/safety.md).

## Related pages

[Usage Guide](Usage-Guide) · [Browser Use](Browser-Use) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) · [Error Codes](Error-Codes)
