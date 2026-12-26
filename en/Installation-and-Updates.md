[简体中文](安装与升级) | **English**

Current version: **`v0.7.3`** (2026-12-26). This page covers installation methods for **Computer Use Win**, browser extension updates, the optional multi-harness setup kit, updates and rollbacks, uninstalling, and where the plugin keeps its data. For a first install, start with [Quick Start](Quick-Start); the official website [computeruse.win](https://computeruse.win/) also offers illustrated guides and a config generator.

## System requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 10 / 11. When `dsh web` runs inside WSL, the plugin reaches Windows `powershell.exe` through WSL interop to drive the Windows desktop. |
| DSH | DSH Desktop or DSH Web. The plugin declares support for DSH `0.1.0` and later; CI runs integration tests against **11 DSH versions** (`0.1.0-rc.6` through `0.3.0-rc.5`), see [Releases and Compatibility](Releases-and-Compatibility). |
| PowerShell | Built-in Windows PowerShell 5.1 is enough; PowerShell 7 is not needed. |
| Node.js | Bundled with DSH Desktop. DSH Web, standalone MCP clients (multiple Windows AI harnesses), and VM or remote Windows targets need Node.js 22 or newer. |
| Browser (optional) | Edge, Chrome, or Firefox 142+ for Computer Use Win Browser Connector `0.2.0`. Separately, the dedicated DSH browser supports experimental headless Firefox WebDriver BiDi. |
| Python (optional) | Only **Local icon detection** needs Python 3.11, see [Settings Guide](Settings-Guide#advanced). |

## Ways to install

| Method | For | Command or action |
|---|---|---|
| DSH Terminal (recommended) | DSH Desktop | `dsh plugin --profile desktop add dsh-computer-use-win` |
| Plugin market | DSH Desktop | Search for `dsh-computer-use-win` in the plugin market in DSH settings |
| DSH Web | `dsh web` started from a command line | `dsh plugin --profile web add dsh-computer-use-win`; needs Node.js 22+; restart `dsh web` afterwards |
| GitHub source | Trying unreleased changes on the default branch | `dsh plugin --profile desktop add github:Yu-tao-Li/dsh-computer-use-win` |
| Other Windows AI clients | Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, and 22 presets + any MCP client | See [Using in other AI clients (optional)](#using-in-other-ai-clients-optional) and [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |

To open DSH Terminal, right-click the DSH icon in the taskbar tray → **Open DSH Terminal**. `dsh plugin` passes its arguments unchanged to pnpm and runs it in the chosen profile's folder; DSH Desktop uses the `desktop` profile.

After installing, always right-click the tray icon, choose **Quit**, and open DSH again. If you only close the window, DSH keeps running in the tray and does not load the new plugin.

For everyday use, install the released version from npm. The GitHub source installs the code on the repository's default branch, which may contain unreleased changes.

### Coexistence with DSH `0.3.0-rc.3`–`0.3.0-rc.5` built-in Computer Use

DSH `0.3.0-rc.3` through `0.3.0-rc.5` enable **DSH Official** Computer Use by default. Installing `v0.7.3` never edits official DSH settings; instead, the neutral composer button and segmented **Default control engine** setting let each chat choose **CUWin Plugin** or **DSH Official** (strictly mutually exclusive; hideable via **Hide composer button…** and restorable under **Settings → Computer Use → Main switches → Show control button in chat**, with **New chat** defaulting to **Last used** and a one-time upgrade migration—see [Usage Guide](Usage-Guide#per-chat-control-and-engine-selection)). Uninstalling Computer Use Win and restarting DSH cleanly restores **DSH Official** with no manual cleanup.

## Browser Connector extension (0.1.2 to 0.2.0)

**Computer Use Win Browser Connector** supports **Edge**, **Chrome**, and **Firefox 142+**—with `v0.7.3`, **`0.2.1`** (zero new browser permissions) is live on Firefox Add-ons and rolling out on Edge Add-ons & Chrome Web Store (`0.2.0` stays compatible with `v0.7.3`):

- Edge: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/jjoeekfcdjepbhjbkfaepdjoaihdnkga?hl=en) (**`0.2.0` is live**)
- Chrome (works for Edge and Brave too): [Chrome Web Store](https://chromewebstore.google.com/detail/gkkafiaamdmjfffnegnineckhabkbmgp?hl=en) (**`0.2.0` is live**)
- Firefox 142+: [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (**`0.2.1` is live**, Gecko ID `computer-use-win@computeruse.win`, also available as a Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) for offline persistent install; official non-default drive Firefox installs such as `D:\Firefox` are detected automatically in `v0.7.3`, `#246`/`#247`; 3-tab sidebar—**Live Tasks / Library / Access & Diagnostics**, without demo recording—and separate from experimental headless Firefox WebDriver BiDi)

### Store rollout (`0.1.2` → `0.2.0`) and local unpacked fallback

- **Store availability:** **[Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/)** serves **`0.2.1`** now (Firefox 142+ MV3, `computer-use-win@computeruse.win`; Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) available for persistent offline installation); **Microsoft Edge Add-ons** and **Chrome Web Store** are rolling out **`0.2.1`** via store review while **`0.2.0` remains live and compatible with `v0.7.3`** (offline Chromium ZIP downloads are available at [`v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/download/v0.7.3/dsh-computer-use-win-extension-0.2.1.zip)).
- **Compatibility:** Existing Chrome/Edge `0.1.2` installations stay compatible for basic single-client control. Features that require **`0.2.0`** include 3-tier access modes and per-session site allow grants, sidebar controls (4 tabs on Edge/Chrome; 3 tabs without demo recording on Firefox), multi-client Broker reuse (`EXTENSION_UPGRADE_REQUIRED` when invoked on `0.1.2`), and task-scoped tab borrowing (`BROWSER_EXTENSION_UPGRADE_REQUIRED` on `0.1.2`).
- **Local unpacked fallback (when store access is unavailable or for developer mode):**
  - **Chrome / Edge / Brave:** In **Settings → Computer Use → Web and browser → Local browser**, expand **Can’t install the extension? See alternatives**, select Edge or Chrome under **Install in**, turn on **Developer mode** on your browser's extensions page, click **Load unpacked**, and select `browser-extension\` inside the [plugin data folder](#plugin-data-folder) (in `v0.7.3`, the bundled developer-mode folder ships `0.2.1` with `#189` Activity history and explicit `0.2.0 → 0.2.1` popup reload confirmation).
  - **Firefox 142+ (signed XPI vs. temporary unsigned ZIP):** For persistent offline installation without opening the AMO page, download the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) and install it via `about:addons` → gear icon → **Install Add-on From File…**. The unsigned `.zip` on [GitHub Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases) and the local `browser-extension-firefox\` folder in the [plugin data folder](#plugin-data-folder) are for temporary debugging only: open `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** and pick `manifest.json` (or the `.zip`); temporary add-ons are removed when Firefox closes and cannot be permanently installed in standard Release Firefox.
- **Elevated primary server, Brave/Firefox discovery & ACLs (`v0.7.1`–`v0.7.3`):** When an elevated primary server creates a local Windows named pipe while the browser launches `browser-host.exe` / `host.mjs` under standard privileges, `v0.7.1` appends only the minimal current-user read/write ACE (`0x0012019B`) so standard-privilege extension hosts connect cleanly without widening directory or pipe ACLs. In `v0.7.2`, Brave's native host registers automatically under Chrome's HKCU key (`#197`/`#198`), and new plugin data folders are created with an atomic private DACL (`#222`). In `v0.7.3`, official Firefox installed in non-default folders such as `D:\Firefox` is detected automatically via read-only registry lookup (`#246`/`#247`).

For temporary testing only, open `about:debugging` and load the unsigned [Firefox ZIP](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases/download/v0.7.3/computer-use-win-0.2.1-amo.zip). For regular use, install the signed Firefox add-on from Mozilla.

## Using in other AI clients (optional)

This project ships as a single npm package, **`dsh-computer-use-win@0.7.3`**, providing the **DeepSeek Harness** plugin together with three CLI commands: `wcu-mcp` (standard local `stdio` MCP server usable by any MCP client), `wcu-settings` (standalone settings and per-instance recovery), and `wcu-install` (setup helper for 22 preset Windows AI harnesses and Antigravity plugin templates).

- **Strictly dormant by default (zero automatic touching):** Bundled harness adapters and templates are **never loaded, never probe installed software, make zero network requests, and never write to external configs** when installing the plugin, starting DSH, starting MCP, opening Settings, or expanding the **Configure other AI clients** card. They run only when you explicitly invoke `wcu-install` or `wcu-settings web --harness <id>`.
- **Install and configure with one command** (22 preset Windows AI harnesses—including **Antigravity**, **OpenClaw**, **Cursor**, **WorkBuddy**, **TRAE**, **Qoder**, OpenCode, Windsurf, Cline, VS Code, Gemini CLI, ZCode, Kimi Code, AutoClaw, LobsterAI, Hermes Agent, Goose, Kilo Code, and GitHub Copilot—plus any MCP client via `wcu-mcp`; requires Node.js 22+):

  ```powershell
  # Single-package global install providing wcu-mcp, wcu-settings, and wcu-install
  npm install -g dsh-computer-use-win@0.7.3

  # Detect installed clients and preview config changes (zero disk writes)
  wcu-install detect
  wcu-install install antigravity --dry-run --json

  # Install the Antigravity plugin and enable signed-in external browser priority
  wcu-install plugin antigravity --prefer-external-browser on

  # Open the hardened local Web Settings UI (isolated per --harness <id>)
  wcu-settings web --harness antigravity
  ```

- **Read-only guide card in DSH Settings:** Open **Settings → Computer Use → Configure other AI clients**, which shows quick picks for `Antigravity`, `OpenClaw`, `Cursor`, `WorkBuddy`, `TRAE`, and `Qoder`, provides a searchable A–Z picker for all 22 presets (`#230`), and explains how any MCP client connects via `wcu-mcp`. Copy install and `--dry-run` preview commands or a guided setup prompt for DSH—with zero network calls and zero host probing.
- **Safety and upgrade boundaries:** `wcu-install` auto-merges JSON only for 7 stable single-schema JSON clients (such as `cursor`, `vscode`, `gemini-cli`, `windsurf`, and `cline`), and outputs copy-paste snippets (`snippet_only`) for **Antigravity**, `openclaw`, `workbuddy`, `trae`, `qoder`, and the other 10 clients without rewriting their files. Future upgrades run in place via `npm install -g dsh-computer-use-win@latest` followed by restarting each client.

See [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) for the full client matrix and environment variables.

## Updating

### One-click update in Settings (0.6.5+)

1. Open **Settings → Computer Use** and click **Check for updates** to the right of the title. When a newer version is available, the title bar shows a soft-blue **Update** button, and the plugin list displays a new-version badge.
2. Click **Update** in the title bar to install that exact version immediately in one click (`#199`) using DSH's own pnpm: it tries the official npm registry first and falls back to the Tencent Cloud or npmmirror mirrors. This skips the plugin market, so you can update on release day. You can also turn on **Auto-update** from the progress card or completion dialog.
3. When it finishes, click **Restart now**. You can also click **Later** and restart afterwards with **Restart to finish** next to the title.

If a task is running, wait for it to finish before updating. You can click **Stop update** until the files start being replaced.

### Auto-update (0.6.6+)

The **Updates** card in Settings has two switches (when a new release is available, you can also enable **Auto-update** directly from the update progress card or completion dialog):

| Switch | Default | What it does |
|---|---|---|
| Auto-check updates | On | Checks npm once when DSH starts. Opening the settings page checks again if the last check failed or is more than 6 hours old. When off, it checks only when you click **Check for updates**. |
| Auto-update | Off | When on, DSH installs a new version as soon as it finds one at startup, without asking; it takes effect after DSH restarts. If DSH is running a task, the plugin folder is in use, or the install fails, it skips this time and shows the reason and **Retry** next to the title. |

**Auto-update** depends on the package manager DSH hands to the plugin. DSH Desktop provides one; `dsh web` started from a command line does not, so the switch is greyed out there. Update from the terminal instead.

### Update from the terminal and in-place standalone upgrades

- **DSH Desktop / DSH Web:** Run the install command again in DSH Terminal, then **Quit** from the tray and reopen DSH (or restart `dsh web`).
- **Standalone MCP clients:** Check for updates with `wcu-settings check-update` or `wcu-install check-update`, then run `npm install -g dsh-computer-use-win@latest` and restart each client.

### 0.6.4 and earlier

The settings page of these versions waits for the plugin market to list a new version, and the market waits until a release is 24 hours old. To skip the wait, update once with the terminal command. From 0.6.5 on, you can always update from the settings page on release day.

### Before upgrading from 0.6.10 or earlier

Fully quit the old DSH Desktop first and make sure no `server.mjs` process is left running. 0.6.10 and 0.6.11+ write the task note files with different lock protocols, and running both at once may interfere. See the historical upgrade note in [Workflows and Task Notes](Workflows-and-Learning).

## Check the installed version

- **DSH Settings:** the title of **Settings → Computer Use** shows the plugin version (such as `v0.7.3`).
- **DSH Terminal:** `dsh plugin --profile desktop list dsh-computer-use-win`
- **Standalone clients:** `wcu-settings check-update` or `wcu-install doctor`

## Roll back to an earlier version

Install a specific version in DSH Terminal, then restart DSH completely:

```powershell
dsh plugin --profile desktop add dsh-computer-use-win@0.6.11
```

If **Auto-update** is on, the next start upgrades to the latest version again; turn it off first if you want to stay on the older one. What changed in each version is in [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases).

## Uninstall

1. In DSH Terminal, run:

   ```powershell
   dsh plugin --profile desktop remove dsh-computer-use-win
   ```

2. **Quit** from the tray and reopen DSH. On DSH `0.3.0-rc.3`–`0.3.0-rc.5`, removing the plugin cleanly restores **DSH Official** Computer Use because official settings were never modified.
3. (Optional) If you configured other AI clients with `wcu-install`, preview and remove managed entries via `wcu-install uninstall <client-id> --dry-run` / `wcu-install uninstall <client-id>`, and optionally run `npm uninstall -g dsh-computer-use-win`.
4. (Optional) Remove **Computer Use Win Browser Connector** on your browser's extensions page.
5. (Optional) After quitting DSH and any browser the plugin used, delete the [plugin data folder](#plugin-data-folder). It holds kept site sign-ins, downloaded files, saved workflows, and task notes, and cannot be recovered once deleted.

## Plugin data folder

In DSH mode, the default location is `%USERPROFILE%\.dsh\dsh-computer-use-win`. When `DSH_HOME` is set, the plugin uses a folder of the same name inside it. Standalone `stdio` clients isolate their settings and data per `WCU_HARNESS_ID` under `%LOCALAPPDATA%\win-computer-use\harnesses\<id>` (default `wincu`), completely separate from DSH data while sharing per-user browser extension native messaging registration.

| Subfolder | Contents |
|---|---|
| `agent-browser\` | Profiles of the dedicated DSH browser, including sign-in data kept by **Keep sign-ins** |
| `downloads\` | Files downloaded by the dedicated DSH browser |
| `test-cases\` | Saved workflows (Markdown files); workflow drafts are in `test-cases\drafts\` |
| `experience\` | Task notes and records |
| `browser-extension\` | Chrome / Edge browser extension files (`0.2.0`) copied out by the plugin; load this folder for a developer-mode install |
| `browser-extension-firefox\` | Unsigned local Firefox 142+ MV3 add-on files (`0.2.0`, `computer-use-win@computeruse.win`) copied out by the plugin; for temporary debugging in `about:debugging` only (for permanent install, use [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/) or the signed `.xpi`) |
| `browser-host\` | Native messaging host binary, Chrome/Edge/Firefox host manifests, and key, readable only by the current Windows user |

### Move it to another drive

Move the whole `.dsh` folder to another drive with a directory junction, and the plugin's new data goes to that drive too.

### Migrate from the old location (#117)

Versions before 0.6.7 kept data in `%LOCALAPPDATA%\dsh-computer-use-win`. If only that old folder exists, the plugin keeps using it after an upgrade, so browser sign-ins, downloads, saved workflows, task notes, and saved VM connections stay. To move them to the new location:

1. Quit DSH from the tray and close the browsers the plugin used. Under the same Windows account, copy the whole old folder to `%USERPROFILE%\.dsh\dsh-computer-use-win`. When copying across drives, keep the NTFS permissions so only you, administrators, and SYSTEM can access the target. If both locations already hold data, compare them first.
2. Once the copy is verified, rename the old folder as a backup. If you installed the extension in developer mode or still use an older plugin, create a directory junction at the old location pointing to the new folder, so the path the browser remembers keeps working:

   ```powershell
   New-Item -ItemType Junction -Path "$env:LOCALAPPDATA\dsh-computer-use-win" -Target "$env:USERPROFILE\.dsh\dsh-computer-use-win"
   ```

   If you set a custom `DSH_HOME`, change `-Target` accordingly.
3. Open DSH and check your workflows and browser sign-ins. When both locations hold data, the plugin reads the DSH folder first and does not merge them.

To undo: quit DSH and the browsers, rename the new folder to keep it, remove the junction from step 2 (only the junction itself), and give the old folder its original name back.

Full details are in the [plugin data folder section of the settings document](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/v0.7.3/docs/computer-use-settings.md#plugin-data-folder).
