[简体中文](安装与升级) | **English**

All ways to install, updating and rolling back, checking the version, uninstalling, and where the plugin keeps its data. For a first install, start with [Quick Start](Quick-Start).

## System requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 10 / 11. When `dsh web` runs inside WSL, the plugin reaches Windows `powershell.exe` through WSL interop to drive the Windows desktop. |
| DSH | DSH Desktop or DSH Web. The plugin declares support for DSH 0.1.0 and later; CI runs integration tests against 7 DSH versions, see [Releases and Compatibility](Releases-and-Compatibility). |
| PowerShell | The built-in Windows PowerShell 5.1 is enough; PowerShell 7 is not needed. |
| Node.js | Bundled with DSH Desktop. DSH Web, standalone MCP clients, and VM or remote Windows targets need Node.js 22 or newer. |
| Python (optional) | Only **Local icon detection** needs Python 3.11, see [Settings Guide](Settings-Guide#advanced). |

## Ways to install

| Method | For | Command or action |
|---|---|---|
| DSH Terminal (recommended) | DSH Desktop | `dsh plugin --profile desktop add dsh-computer-use-win` |
| Plugin market | DSH Desktop | Search for `dsh-computer-use-win` in the plugin market in DSH settings |
| DSH Web | `dsh web` started from a command line | `dsh plugin --profile web add dsh-computer-use-win`; needs Node.js 22+; restart `dsh web` afterwards |
| GitHub source | Trying unreleased changes on the default branch | `dsh plugin --profile desktop add github:Yu-tao-Li/dsh-computer-use-win` |
| Standalone MCP client | MCP clients other than DSH | See [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) |

To open DSH Terminal, right-click the DSH icon in the taskbar tray → **Open DSH Terminal**. `dsh plugin` passes its arguments unchanged to pnpm and runs it in the chosen profile's folder; DSH Desktop uses the `desktop` profile.

After installing, always right-click the tray icon, choose **Quit**, and open DSH again. If you only close the window, DSH keeps running in the tray and does not load the new plugin.

For everyday use, install the released version from npm. The GitHub source installs the code on the repository's default branch, which may contain unreleased changes.

## Updating

### One-click update in Settings (0.6.5+)

1. Open **Settings → Computer Use** and click **Check for updates** to the right of the title. When a new version exists, the button turns into **Update**.
2. Click **Update**. The plugin installs that exact version from npm with DSH's own pnpm: it tries the official npm registry first and falls back to the Tencent Cloud or npmmirror mirrors. This skips the plugin market, so you can update on release day.
3. When it finishes, click **Restart now**. You can also click **Later** and restart afterwards with **Restart to finish** next to the title.

If a task is running, wait for it to finish before updating. You can click **Stop update** until the files start being replaced.

### Auto-update (0.6.6+)

The **Updates** card in Settings has two switches:

| Switch | Default | What it does |
|---|---|---|
| Auto-check | On | Checks npm once when DSH starts. Opening the settings page checks again if the last check failed or is more than 6 hours old. When off, it checks only when you click **Check for updates**. |
| Auto-update | Off | When on, DSH installs a new version as soon as it finds one at startup, without asking; it takes effect after DSH restarts. If DSH is running a task, the plugin folder is in use or the install fails, it skips this time and shows the reason and **Retry** next to the title. |

**Auto-update** depends on the package manager DSH hands to the plugin. DSH Desktop provides one; `dsh web` started from a command line does not, so the switch is greyed out there. Update from the terminal instead.

### Update from the terminal

Run the install command again in DSH Terminal, then **Quit** from the tray and reopen DSH.

### 0.6.4 and earlier

The settings page of these versions waits for the plugin market to list a new version, and the market waits until a release is 24 hours old. To skip the wait, update once with the terminal command. From 0.6.5 on, you can always update from the settings page on release day.

### Before upgrading to 0.6.11

Fully quit the old DSH Desktop first and make sure no `server.mjs` process is left running. 0.6.10 and 0.6.11 write the experience files with different lock protocols, and running both at once may interfere. See [Workflows and Learning](Workflows-and-Learning#upgrading-to-0611).

## Check the installed version

- Settings: the title of **Settings → Computer Use** shows the plugin version.
- Terminal: `dsh plugin --profile desktop list dsh-computer-use-win`

## Roll back to an earlier version

Install a specific version in DSH Terminal, then restart DSH completely:

```powershell
dsh plugin --profile desktop add dsh-computer-use-win@0.6.10
```

If **Auto-update** is on, the next start upgrades to the latest version again; turn it off first if you want to stay on the older one. What changed in each version is in [Releases](https://github.com/Yu-tao-Li/dsh-computer-use-win/releases).

## Uninstall

1. In DSH Terminal, run:

   ```powershell
   dsh plugin --profile desktop remove dsh-computer-use-win
   ```

2. **Quit** from the tray and reopen DSH.
3. (Optional) Remove the **dsh-computer-use-win Browser Connector** on your browser's extensions page.
4. (Optional) After quitting DSH and any browser the plugin used, delete the [plugin data folder](#plugin-data-folder). It holds kept site sign-ins, downloaded files, saved workflows and learning notes, and cannot be recovered once deleted.

## Plugin data folder

The default location is `%USERPROFILE%\.dsh\dsh-computer-use-win`. When `DSH_HOME` is set, the plugin uses a folder of the same name inside it.

| Subfolder | Contents |
|---|---|
| `agent-browser\` | Profiles of the DSH browser, including sign-in data kept by **Keep sign-ins** |
| `downloads\` | Files downloaded by the DSH browser |
| `test-cases\` | Saved workflows (Markdown files); recorded drafts are in `test-cases\drafts\` |
| `experience\` | Learning notes and records |
| `browser-extension\` | The browser extension files the plugin copies out; load this folder for a developer-mode install |
| `browser-host\` | The extension's native messaging host and key, readable only by the current Windows user |

### Move it to another drive

Move the whole `.dsh` folder to another drive with a directory junction, and the plugin's new data goes to that drive too.

### Migrate from the old location (#117)

Versions before 0.6.7 kept data in `%LOCALAPPDATA%\dsh-computer-use-win`. If only that old folder exists, the plugin keeps using it after an upgrade, so browser sign-ins, downloads, saved workflows, notes and saved VM connections stay. To move them to the new location:

1. Quit DSH from the tray and close the browsers the plugin used. Under the same Windows account, copy the whole old folder to `%USERPROFILE%\.dsh\dsh-computer-use-win`. When copying across drives, keep the NTFS permissions so only you, administrators and SYSTEM can access the target. If both locations already hold data, compare them first.
2. Once the copy is verified, rename the old folder as a backup. If you installed the extension in developer mode or still use an older plugin, create a directory junction at the old location pointing to the new folder, so the path the browser remembers keeps working:

   ```powershell
   New-Item -ItemType Junction -Path "$env:LOCALAPPDATA\dsh-computer-use-win" -Target "$env:USERPROFILE\.dsh\dsh-computer-use-win"
   ```

   If you set a custom `DSH_HOME`, change `-Target` accordingly.
3. Open DSH and check your workflows and browser sign-ins. When both locations hold data, the plugin reads the DSH folder first and does not merge them.

To undo: quit DSH and the browsers, rename the new folder to keep it, remove the junction from step 2 (only the junction itself), and give the old folder its original name back.

Full details are in the [plugin data folder section of the settings document](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/computer-use-settings.md#plugin-data-folder).
