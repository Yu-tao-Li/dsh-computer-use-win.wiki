[简体中文](浏览器操控) | **English**

Web tasks use browser control first: Computer Use Win reads the page structure and acts on elements instead of guessing coordinates from screenshots, and it does not take your mouse and keyboard. Updated for `v0.7.2`, this page covers the two kinds of browser, Edge / Chrome / Firefox 142+ Browser Connector `0.2.0` vs. `0.1.2`, Brave and Chrome++ support, kept sign-ins, experimental headless Firefox (WebDriver BiDi), portable browsers, the WSL2 two-path guide, and web-engine concurrency and desktop–browser handoff features.

![Browser control example](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-browser-use-hd-en.png)

## Two kinds of browser

| | Local browser (recommended) | Dedicated DSH browser |
|---|---|---|
| What it is | Your own Edge, Chrome, or Firefox 142+ | A browser the plugin starts separately, with a DSH-blue window frame |
| How it connects | Browser Connector extension; remote debugging (Chrome / Edge) when the extension can't be installed | No setup; starts when needed |
| Sign-ins | Sites you are already signed in to | None by default; turn on **Keep sign-ins** |
| Multi-client | Extension `0.2.0` lets DeepSeek Harness Desktop and 22+ standalone MCP clients (Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, and more) share the browser concurrently with per-client tab isolation | Managed per plugin instance; multiple DSH sessions sharing a kept profile coordinate over a private named pipe |
| Best for | Tasks that need your signed-in accounts | Tasks that should stay apart from your everyday browsing |

**Default routing**: a connected local browser comes first (the extension before remote debugging); when none is connected, the plugin uses the Dedicated DSH browser automatically.

- When the agent opens a URL with `set_value` on `new-tab`, the browser is chosen in that order; `dsh:new-tab` or the neutral alias `agent:new-tab` always opens it in the Dedicated DSH browser.
- With **Main switches → Browser control** turned off, no browser starts and web calls return `WCU_BROWSER_DISABLED`.
- In **Virtual machine** desktop mode, the browser runs inside the VM and does not connect to the extension on this PC.

## Browser extension (recommended)

Once the DSH plugin has registered the native host for your Windows account and you have installed **Computer Use Win Browser Connector**, DeepSeek Harness Desktop and standalone Windows AI clients (Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, and others) can work directly in your Edge, Chrome, or Firefox 142+. `wcu-install` only configures the client. After reconnecting, follow the prompts to authorize access to existing tabs.

> **Store status and browser scope (`v0.7.2` / extension `0.2.0`)**:
> - **Microsoft Edge Add-ons**: **`0.2.0`** is live and available directly from the store.
> - **Chrome Web Store**: **`0.2.0`** is live and available directly from the store (also works on Brave; `v0.7.2` automatically registers the Brave native host under Chrome's HKCU key, `#197`/`#198`). Offline Chromium ZIP downloads stay pinned to [`v0.7.1/dsh-computer-use-win-extension-0.2.0.zip`](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/download/v0.7.1/dsh-computer-use-win-extension-0.2.0.zip); the bundled `browser-extension\` developer-mode folder in `v0.7.2` also includes the `#189` **Activity history** view.
> - **Firefox 142+ (MV3 add-on `0.2.0`, added in `v0.7.1`, `#186`)**: **`0.2.0`** (Gecko ID **`computer-use-win@computeruse.win`**) is **live on [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)**. For permanent installation with automatic updates, install directly from the store or install the Mozilla-signed XPI package ([`computer_use_win-0.2.0.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi)) offline; unsigned ZIP packages from GitHub Releases or local `browser-extension-firefox\` folders are for temporary `about:debugging` debugging only (removed when Firefox restarts). This add-on connects to your signed-in personal Firefox and is distinct from the separate experimental headless [Firefox family (experimental)](#firefox-family-experimental) (WebDriver BiDi) mode under **Dedicated DSH browser**.

<p>
  <a href="https://microsoftedge.microsoft.com/addons/detail/jjoeekfcdjepbhjbkfaepdjoaihdnkga?hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-edge-en-dark.png"><img alt="Get Computer Use Win Browser Connector from Microsoft Edge Add-ons" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-edge-en-light.png" height="56"></picture></a>
  <a href="https://chromewebstore.google.com/detail/gkkafiaamdmjfffnegnineckhabkbmgp?hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-chrome-en-dark.png"><img alt="Get Computer Use Win Browser Connector from the Chrome Web Store" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-chrome-en-light.png" height="56"></picture></a>
  <a href="https://addons.mozilla.org/firefox/addon/computer-use-win/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-firefox-en-dark.png"><img alt="Get Computer Use Win Browser Connector from Firefox Add-ons" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-firefox-en-light.png" height="56"></picture></a>
</p>

### Compatibility and installation

| Extension version | Distribution | Plugin version needed | Capabilities |
|---|---|---|---|
| **`0.1.2`** (legacy store installs) | Earlier Chrome/Edge installs | `0.6.6+` (Chrome) / `0.6.7+` (Edge) / `v0.7.0+` | Basic single-client control, single-tab approval, single-tab demo recording, and Library search; multi-client Broker reuse returns `EXTENSION_UPGRADE_REQUIRED` and task-scoped tab borrowing returns `BROWSER_EXTENSION_UPGRADE_REQUIRED` |
| **`0.2.0`** (Edge / Chrome / Brave) | **Live on Edge Add-ons & Chrome Web Store**, or Load unpacked in developer mode | `v0.7.0+` | Full feature set: 3 access modes and same-origin session grants, 4-tab side panel (including Demo recording) with `Ctrl+K`, Level-4 PageOps, task-scoped borrowing of up to 20 tabs, Class B 6-factor confirmations, multi-client Primary/Secondary Broker, Connection locked protection, and opt-in `notifications` (bundled developer-mode folder in `v0.7.2` also includes Activity history `#189`) |
| **`0.2.0`** (Firefox 142+ MV3, `#186`) | **Live on [Firefox Add-ons (AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** or Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) (persistent); unsigned ZIP / `about:debugging` for temporary debugging only | `v0.7.1+` | Gecko ID `computer-use-win@computeruse.win`; 3 access tiers, 30-min in-memory same-origin grants, 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics** — Demo recording hidden), Privacy curtain, Class A/B gates, and multi-client session isolation; declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` (no optional `notifications`) |

> Older extension `0.1.1` cannot record workflows and returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`; update to `0.1.2` or `0.2.0`.

**Install steps**:

1. Open **Settings → Computer Use → Web and browser** and select **Connect** next to Edge, Chrome or Firefox under **Local browser**. Open the store or copy the setup prompt for DSH.
2. Install the extension: on Edge, install `0.2.0` directly from Edge Add-ons; on Chrome (or Brave), install `0.2.0` directly from the Chrome Web Store; on Firefox 142+, install `0.2.0` directly from [Firefox Add-ons (AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) or install the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi) offline (unsigned ZIP / `about:debugging` temporary loading is for development/testing only and does not persist across Firefox restarts).
3. Once installed, the persistent top **Service status** bar and Settings card show the browser as **Connected**. If installed but not connected, click **Refresh**, **Show details**, or run **Connection diagnostics** to inspect browser profiles, native host registration, and the extension switch.

If the store is unavailable, expand **Can’t install the extension? See alternatives** and choose a browser under **Install in**. This only changes the instructions and the prompt you can copy to DSH. Use the path shown in Settings.

- **Edge and Chrome**. Open the extensions page, enable Developer mode and load the `browser-extension` folder.
- **Firefox**. Go to `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on** and select `manifest.json` in `browser-extension-firefox`. Repeat after restarting Firefox. For a persistent installation use Firefox Add-ons or the signed XPI.

**Local bridge, multi-client brokering, and permissions**:

- **Multi-client Named Pipe Primary/Secondary Broker, Brave support & elevated pipe fix (`0.2.0` / `v0.7.1`–`v0.7.2`)**: connects over a current-user authenticated Windows named pipe (mutual HMAC challenge-response) so DeepSeek Harness Desktop and standalone MCP clients can connect concurrently to the same browser with per-client session and tab isolation (distinct colored tab groups). Edge/Chrome/Brave and Firefox each register their native-messaging host manifest (in `v0.7.2`, Brave's native host registers under Chrome's HKCU key `#197`/`#198`; Firefox registers `com.dsh.computer_use.firefox.json` under `HKCU\Software\Mozilla\NativeMessagingHosts`). `v0.7.1` fixes same-user `EACCES` named-pipe denials between elevated primary servers and standard-privilege browser extension hosts (`#187`, `#188`) by appending only the minimal current-user client read/write ACE `0x0012019B` to elevated primary pipes (excluding `FILE_CREATE_PIPE_INSTANCE`, `DELETE`, `WRITE_DAC`, and `WRITE_OWNER`, and never granting `Everyone`/`Anonymous` write access); Connection diagnostics Layer 2 (**Local extension connection**) retains boolean elevation status and surfaces redacted privilege-mismatch and NTFS ACL guidance (`#208`, `#219`, `#222`). On legacy `0.1.2` extensions, a second client attempting Broker reuse receives `EXTENSION_UPGRADE_REQUIRED`.
- **Win11 Smart App Control fallback**: the local native-messaging host is compiled on this PC from `browser-host.cs` (~10 KB); if Windows 11 Smart App Control blocks the unsigned binary, the plugin automatically falls back to the Node host (`host.mjs`) without asking you to disable OS protections.
- **Permissions**:
  - **Edge / Chrome `0.2.0`**: declares 7 required permissions (`debugger`, `nativeMessaging`, `tabs`, `storage`, `tabGroups`, `sidePanel`, `alarms` — matching `0.1.2`) plus opt-in `notifications` (local bilingual desktop alerts for human handoff/Privacy curtain, high-risk confirmations, or connection locks), Library (`bookmarks`, `history`, `sessions`, `topSites`, `downloads` — task downloads and history search), and `contextMenus`.
  - **Firefox 142+ MV3 `0.2.0` (`computer-use-win@computeruse.win`)**: declares `browsingActivity`, `websiteContent`, and optional `bookmarksInfo` data disclosures, uses standard WebExtension permissions (`nativeMessaging`, `tabs`, `activeTab`, `scripting`, `storage`, `alarms`, `webNavigation`, `<all_urls>`) and optional Library permissions (`bookmarks`, `history`, `sessions`, `topSites`, `downloads`; no optional `notifications`).
  - Both builds contain no remote code, run no dynamic JS (`eval` / `new Function`), and keep `incognito: "not_allowed"` (private/incognito windows are never accessed).

### Access modes, same-origin session grants, and tab access (extension `0.2.0`)

Switch between three access modes in the side panel's **Access & Diagnostics** tab:

| Access mode | Behavior |
|---|---|
| **Strict single-tab** | Confirms every existing tab individually; disables and clears site-wide session grants (also active while downgraded by the denial circuit breaker) |
| **Balanced borrow** | Reuses authorization within the current task and origin, and allows opt-in same-origin session grants |
| **Trusted sites** | Skips low-risk read prompts only for exact HTTPS origins you explicitly add; writes and high-risk gates still apply |

**Tab approval and `#178` Allow this site (session)**:

- **Task-opened tabs**: only tabs created directly via `Target.createTarget` are owned task tabs (grouped into per-client colored tab groups automatically). Page-opened child tabs never implicitly inherit ownership or close rights.
- **Single-tab approval**: the first time an existing tab is used, click the extension toolbar icon, verify the origin, and click **Allow this tab**. Single-tab write approvals stay bound to document reloads (`docEpoch`) and remain independent of site session grants.
- **Allow this site (session) (`#178`)**: in **Balanced borrow** or **Trusted sites** mode, the confirmation prompt also offers **Allow this site (session)** to grant same-origin `read_write` (Read and write) access across **already-open and newly opened tabs** (including same-origin links, reloads, and same-origin `target="_blank"` child tabs) on that exact origin:
  - **In-memory only, up to 30 minutes**: auto-detaches on expiry; cleared and never restored across passive disconnect, Stop, toggle-off, switching to **Strict single-tab** mode / denial circuit breaker, revoking all borrowed-tab access for the session, or MV3 Service Worker restart (revoking a single `taskId`'s borrowed tabs keeps the session grant intact).
  - **Hard boundaries**: never escalates `read_only` borrowed tabs, rejects cross-origin and subframe targets, **never grants close rights on user tabs**, and leaves Class A/B takeover and confirmation gates unchanged.
  - **Cross-origin detach and manual revoke**: navigating a connected tab to another origin detaches that tab immediately (leaving the original site grant until revoked or expired); revoke active session grants for the displayed exact origin in the popup at any time to detach tabs without independent authorization.
- **`chrome.storage.session` MV3 restart reconciliation**: short-lived tab/task leases, revocation epochs, tab-group anchors, and active Privacy curtain state live in browser-memory `chrome.storage.session` (cleared when the browser closes) so MV3 Service Worker restarts reconcile permissions safely (downgrading unverified `read_write` leases).

**Task-scoped tab borrowing and revoking access (up to 20 tabs, `0.2.0`)**:

- Using `windows_computer_use_tools` (`browser_borrow` / `browser_return`) with your explicit approval in the side panel or popup, a task can borrow up to **20** open non-incognito tabs with per-tab `read_only` (**Read-only**) or `read_write` (**Read and write**) access (`0.1.2` returns `BROWSER_EXTENSION_UPGRADE_REQUIRED`).
- Borrowed tab access is revoked automatically when the task ends, or manually via **Revoke access** / **Revoke all access** in the extension (applies only to borrowed tabs; never revokes site approvals or optional browser permissions); **the plugin never closes your own tabs**, and `read_only` access blocks downloads.
- Owned task tabs that navigate onto restricted pages (`chrome://`, etc.) can still be closed or navigated away without reading restricted content or touching user tabs.
- When your tabs are listed, query strings, fragments, and embedded credentials are stripped from URLs.

### 4-tab side panel, risk gates, and Level-4 PageOps (extension `0.2.0`)

Open the extension sidebar (with `Ctrl+K` / `/` quick command palette for tabs, workflows, and recipes). Edge and Chrome provide 4 tabs; Firefox 142+ provides a **3-tab sidebar** (**Live Tasks / Library / Access & Diagnostics** — **Demo recording** is hidden on Firefox):

| Side panel tab | What it does |
|---|---|
| **Live Tasks** | Inspect connected/borrowed tabs (with **Revoke access** / **Revoke all access**), manage handoffs and Privacy curtain, approve Class B 6-factor confirmations, and review right-click Context Inbox snippets (Edge / Chrome) |
| **Demo recording** | Edge / Chrome only (hidden on Firefox): start and stop controlled single-tab **Demo recording** (**Start recording / Stop recording**) directly from the trusted extension UI (zero plaintext or passwords recorded; see [Workflows and Task Notes](Workflows-and-Learning)); distinct from **Activity history** (**Turn on/off activity history**) |
| **Library** | Local on-demand search across bookmarks, history, recently closed sessions, top sites, and downloads (each asks its own optional permission; Firefox bookmark sharing also requires optional `bookmarksInfo`; preview and tick up to 10 entries, then click **Share selected**; expires after 3 minutes; unavailable in incognito/private windows) |
| **Access & Diagnostics** | Switch the 3 access modes, edit exact-HTTPS trusted sites, manage optional permissions and circuit-breaker state, run 10-class diagnostics, and view page-provided tool metadata without auto-invoking (`webMcpTools` / `<form toolname>`, no page code executed) |

**Class A / Class B risk gates and Privacy curtain**:

- **Class A high-risk actions**: password fields, OTP / SMS "Get Code", payments, local file uploads, native OS dialogs, `beforeunload` prompts, and QR/SSO login iframes always require human takeover across all three access modes. While the **Privacy curtain** is on, page reading and screenshots are paused (along with recording and right-click forwarding) until you complete the step and click **I'm done, continue** (cleared deterministically on stop, disconnect, toggle-off, or tab close).
- **Class B sensitive writes**: non-read-only form submits, deletes, and exports display a single-use **6-factor confirmation card** bound to origin, target, action, and expiry, and run a local sanitized scan warning on up to **5 pre-checked non-sensitive checkboxes** in the same `<form>` (such as auto-renew or marketing opt-ins) without reading passwords or sensitive field values.

**Level-4 PageOps**: bundled static page helpers (zero dynamic JS) handle native clear and async paste for rich editors (ProseMirror, Slate, Lexical, Feishu, etc.), allowlisted `pasteHtml`, Cascader and virtual-select widgets, and inner-scroller sticky-header rescue.

### Indicators, stopping, reconnecting, and Connection locked

- While connected to a tab on Edge / Chrome, the browser displays its native debugging bar below the address bar and a non-clickable, pointer-pass-through blue indicator inside the page. Reading and writing cross-site iframes requires Chrome 125 or later.
- Click **Stop all actions in this browser** (compact: **Stop all actions**) in the extension popup or side panel to halt all active browser actions in this browser (`COMPUTER_USE_STOPPED_BY_USER`); the next turn resumes normally.
- **Connection locked (`0.2.0`)**: clicking **Cancel** on Edge/Chrome's native debugging bar immediately detaches tabs, stops the turn (`DSH.userStopped` / `COMPUTER_USE_STOPPED_BY_USER`), and enters **Connection locked** (`canceledLock`), blocking automatic reconnection until you explicitly click **Unlock connection** in the extension menu or side panel. Stopping browser control in Firefox likewise enters **Connection locked** until you click **Unlock connection**.
- **Reconnect now**: click **Reconnect now** in the extension popup or side panel to trigger immediate reconnection without restarting the browser.
- Turn off **Allow AI clients to control this browser** to disconnect and stay paused across restarts, disable **Browser extension** in Settings, or remove the extension from the browser.

Full data and permissions details are in the [extension privacy notice](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-extension-privacy.md).

## Remote debugging

A fallback for when the extension can't be installed. Under **Local browser**, expand **Can't install the extension? See alternatives**, then select **Auto-detect**, **Edge** or **Chrome** under **Remote debugging**. This setting is independent of **Install in** and the dedicated DSH browser.

- The switch is off by default. **Every new connection must be allowed in the browser**; the plugin cannot remember that choice.
- One connection belongs to the whole plugin service and is shared by all chats while it runs. Restarting DSH, changing tool or browser settings, or updating the plugin means connecting again.
- While connected, the browser shows a notice that it is being controlled by automated test software. When the plugin ends, it only disconnects and does not close your browser.
- Other programs on this PC can also ask to control that browser; the browser asks you about them as well.

## Dedicated DSH browser

A browser the plugin starts separately, fully apart from your everyday browsing.

- **A temporary blank profile by default**: no extensions, and none of your sign-ins, cookies or history.
- **Starts when needed, closes by itself**: it closes when DSH quits; a headless browser closes after 10 idle minutes and a visible one after 2 idle hours, and page activity extends the timer.
- **Easy to recognize**: the window frame is DSH blue; the active tab shows a blue arrow icon; a small glowing arrow rests where the plugin clicks on the page. It does not block clicks and does not appear in screenshots.
- **Leaves your mouse alone**: ordinary page actions do not move the system pointer. Chrome's JavaScript dialogs may come to the front briefly.
- With **Show dedicated browser window** off, the browser runs in the background without a window (headless).

### Which browser it uses

Choose under **Web and browser → Dedicated DSH browser → Browser**:

| Option | How the plugin finds it |
|---|---|
| Default | The Windows default browser if it is Edge or Chrome; otherwise an installed Chrome or Edge |
| Edge, Chrome | The installed one |
| Firefox (experimental) | First checks whether the Windows default browser is in the Firefox family, then programs registered in the registry |
| Custom | The program you enter; with no path, the same search as **Default** |

### Keep sign-ins

Off by default. When on, sites you sign in to in the Dedicated DSH browser stay signed in.

- The first time a site needs a sign-in, the agent asks you to sign in once in that blue-framed window; **you type the password and verification code yourself**. If **Show dedicated browser window** is off, turn it on first.
- **Keep scope**:
  - **All sites** (default): every site you signed in to in the Dedicated DSH browser stays signed in. The data is under `agent-browser` in the plugin data folder, one copy per browser.
  - **Selected sites**: only the HTTPS sites you list (up to 64) keep sign-ins; other sites open in a temporary profile. With an empty list, no site is kept.
- **Domain match**: Include subdomains (entering `github.com` also covers `gist.github.com`) or Exact domain only.
- **Sign-in data**: Isolated per site (one set per site, never shared; the safest) or Shared (sites on the list share one profile, which helps sign-in redirects). For sites that rely on third-party single sign-on (OAuth / SSO), choose Shared, or use **All sites** or the local browser extension instead.
- Turning the switch off, removing a site from the list, or clicking **Clear list** **does not delete** saved sign-in data. To remove saved sign-in data for the Dedicated DSH browser, use the clear-data controls on the settings page, or delete the folder by hand after quitting DSH. Tightening the policy blocks browser calls synchronously (`WCU_BROWSER_SIGNIN_APPLYING`) until the rebuilt bridge is ready.
- With Edge, Edge signs this profile in with the Microsoft account on Windows automatically, so Microsoft's own sites start out signed in. Choose Chrome if you don't want that.

> **Note**: Keeping sign-ins means the plugin acts on those sites as you; text on a page may try to steer the agent; and the sign-in data sits in a local folder that other programs under the same Windows account can read. Keep only the sites you need.

When several DSH sessions use the same kept profile, they share one browser through a private Windows named pipe, and the last session to exit closes it properly and saves cookies. If sessions disagree on **Show dedicated browser window**, you get a conflict (`BROWSER_VISIBILITY_CONFLICT`); end the old session or make the settings match, then try again.

## Firefox family (experimental)

To work directly in your signed-in Firefox 142+ browser, use the [Computer Use Win Browser Connector `0.2.0` (Firefox 142+ MV3)](#browser-extension-recommended) added in `v0.7.1` (Gecko ID `computer-use-win@computeruse.win`, live on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/) and available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5422706/computer_use_win-0.2.0.xpi); unsigned ZIP / `about:debugging` is for temporary debugging only). This section covers the separate experimental headless **WebDriver BiDi** mode used by the **Dedicated DSH browser** for Firefox and its forks (such as Iceweasel).

- A Firefox started by the plugin **runs only in the background** (headless); choosing Firefox turns off **Show dedicated browser window** on the settings page. Choose the personal Firefox extension, Chrome, or Edge when you need a visible window or manual sign-in.
- It does not support the blue status cues, visible sign-in, sharing between sessions, per-site allowlist isolation (`BROWSER_SIGNIN_ALLOWLIST_UNSUPPORTED_IN_FIREFOX`), or `batch` `target` / `expect` / `click.modifiers` / `thenKeys` (failing explicitly with `BROWSER_BIDI_UNSUPPORTED`).
- In `v0.7.0`, Firefox BiDi adds pre-write document-instance binding (preventing writes after node detachment or navigation), `element_info(x, y)`, `treeDeltaBase`, and sensitive-attribute redaction; `v0.7.1` fixes BiDi `<output>` role mapping and adds custom `firefox.exe` detection.
- You can also connect a Firefox you started yourself: start it with a dedicated automation profile and `--remote-debugging-port`, then set `WCU_BROWSER_BIDI_URL`, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables).

| Browser | Version | Result |
|---|---|---|
| Firefox (official) | 161.0 | Works; tested in Windows Sandbox on 2026-11-29 |
| Firefox (official) | 158 | Works; used by the plugin's own live tests |
| Iceweasel | 161.0 | Tested and works, but not recommended: unsigned, and built with Firefox's own sandbox turned off |

Common reasons it won't start:

| Symptom | Cause | What to do |
|---|---|---|
| Times out after 20 seconds with only a headless line of output; or `BROWSER_POLICY_BLOCKED` | The enterprise policy `DisableDeveloperTools` turned off developer tools | Open `about:policies` in the address bar to check; remove the policy or use another browser |
| `Firefox exited 3221225781` | The VC++ runtime is missing | Install the [Microsoft Visual C++ 2015–2022 x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| `spawn UNKNOWN` | Smart App Control blocked an unsigned program | Use a signed browser, such as the official Firefox |
| `BROWSER_PROFILE_IN_USE` | Another browser process is using the profile folder | End that browser's process in Task Manager and try again |

## Portable browsers and custom paths (including Chrome++)

Portable browsers are not registered with Windows. Choose **Custom** and enter the full path of the browser executable (`.exe`), for example `D:\Iceweasel\App\Iceweasel.exe` or a portable **Chrome++** `chrome.exe`; both the Firefox and Chromium families work.

- **Chrome++ portable support (`#159`, `#195`/`#196`)**: `v0.7.0` adds launch-flag isolation, `--disable-features` merging, UNC-safe `Data` folder discovery, and Connection diagnostics checks, and `v0.7.2` adds Chrome++ `version-<arch>.dll` setdll build detection; you can also click **Register browser** under **Service status → Show details** (or **Connection diagnostics**) Layer 3 (**Browser extension connection**).
- Click **Check** next to the path to test-launch the browser once in the background with a temporary profile (waiting up to 20 seconds). Without the settings page, set `WCU_BROWSER_EXE` instead. Details are in [browser-setup.md](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-setup.md) (Chinese).

## Running in WSL2 (two-path guide)

Windows browser extension named pipes cannot cross the WSL2 boundary; the extension native host only attaches to Windows clients. When running `dsh web` or the standalone server inside WSL2, check the **WSL2 diagnostics** card in **Service status → Show details** (or **Connection diagnostics**) (showing `NAT`/`Mirrored` networking, WSLg display status, and a copyable `.wslconfig` snippet), and pick one of two paths:

| Path | Best for | Requirements and limits |
|---|---|---|
| **Path 1: Dedicated Linux browser inside WSL2** | Web tasks that do not need Windows personal browser sign-ins | Discovers installed Linux Chrome, Chromium, or Edge via `--remote-debugging-pipe` (never auto-downloads a browser); visible windows require WSLg (otherwise `BROWSER_DISPLAY_UNAVAILABLE` → turn off **Show dedicated browser window** for headless); ephemeral profiles stay on POSIX storage; **Keep sign-ins** is not supported in WSL (`BROWSER_KEPT_PROFILE_UNSUPPORTED_IN_WSL`) |
| **Path 2: Remote debugging to Windows Chrome/Edge (`mirrored` networking)** | Tasks needing already-signed-in tabs in Windows Chrome or Edge | Enable WSL2 mirrored networking by adding `[wsl2]` and `networkingMode=mirrored` to Windows `%USERPROFILE%\.wslconfig`, then running `wsl --shutdown` in PowerShell and reopening WSL2. Reads Windows `DevToolsActivePort` read-only via `wslpath` (`nat` mode reports `natUnreachable`), connects over `127.0.0.1` loopback with the browser's Allow prompt, and maps Windows downloads back to Linux paths |

## How web actions behave in `v0.7.0`

- **Multi-conversation browser tab concurrency**: multiple chats working on separate tabs interleave via `mcp/activity.mjs` per-RPC turn ownership switching, backed by a **15-second cross-conversation in-flight RPC wait queue** (same-tab conflicts still return `COMPUTER_USE_BUSY` immediately). Hardware `Esc` wakes and cancels queued calls; when another chat holds the lock (`COMPUTER_USE_BUSY`), calling passive `wait` wakes early as soon as the lock releases.
- **Read-only multi-step collection (`batch.collectObservations`, `#136`)**: passing `collectObservations: "content" | "outline"` on a browser `batch` traverses multiple same-origin list or email detail items in one call under a `<10 KiB` UTF-8 whole-response budget (preserving short items verbatim, applying 7:3 head+tail truncation with `truncated: true` on long items, folding repeated headers/footers, skipping returns to the starting list URL, citing the baseline step on exact repeats, supporting `Alt+ArrowLeft`/`Alt+ArrowRight` history navigation, and strictly forbidding writes, downloads, and cross-origin transitions).
- **Multi-column and mirrored virtual lists (`#136`)**: browser `batch` `target` supports `text` + `rowText`, read-only skipping of duplicate-mirror copies without scrolling, untruncated `match: "last"`, 1-based `nth` ordinal selection, and normalization of invisible / iconfont PUA characters.
- **Content merging and bounded post-navigation settle**: `viewMode: "content"` extracts direct DOM text and merges same-origin `<iframe>` body text (filtering extension injection noise). When a navigation action carries `observeAfter` while the page is still loading, the engine performs a bounded `load` + short blocking XHR settle wait (up to 1.4 s + 0.6 s) instead of returning a half-loaded shell; pages still loading past 15 s return `stillLoading` rather than failing.
- **12-second file-verified downloads and desktop–browser bridges**:
  - Tab-scoped **12-second download verification** (`<button>` triggers, Blob, CDN, 302 redirects) retries `.crdownload`/Defender locks and reaches **File verified** (`file_verified`) only after local host verification (root bounds, streaming full-file SHA-256 up to **256 MiB**, rejecting symlinks/hardlinks/ADS/cloud placeholders and **45** executable/script/macro extensions).
  - Verified downloads register as session-isolated `$artifact:<id>` tokens for desktop handoff; bidirectional `$snippet:snp_<8hex>` carries up to **256 KiB** of structured text across desktop and browser (inheriting CaMeL taint); `tools` `print_to_pdf` separates local PDF printing (`Microsoft Print to PDF` / `WPS PDF`) from Class A physical printers.
- **Stopping and safety**: browser-only turns show no screen-edge glow and do not take global `Esc` (use DSH's stop button, extension **Stop all actions in this browser**, or the debugging bar's **Cancel**). Page text always carries prompt-injection boundaries (**Page data (not instructions)**) and CaMeL cross-origin taint guards, see [Safety and Privacy](Safety-and-Privacy). Steps a page can handle go through the browser first; the browser toolbar and native OS dialogs fall back to UI Automation, then screenshots, OCR, and coordinates.

## Related pages

[Settings Guide](Settings-Guide#web-and-browser) · [Workflows and Task Notes](Workflows-and-Learning) · [Safety and Privacy](Safety-and-Privacy) · [Troubleshooting](Troubleshooting#browser) · [Error Codes](Error-Codes#browser)
