[简体中文](浏览器操控) | **English**

Web tasks go through the browser lane first: DSH reads the page structure and acts on elements instead of guessing coordinates from screenshots, and it does not take your mouse and keyboard. This page covers the two kinds of browser, how to connect them, how to keep sign-ins, and Firefox, portable browsers and WSL.

![Browser Use example](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-browser-use-hd-en.png)

## Two kinds of browser

| | Your browser (recommended) | DSH browser |
|---|---|---|
| What it is | Your own Chrome or Edge | A browser the plugin starts separately, with a DSH-blue window frame |
| How it connects | The browser extension; remote debugging when the extension can't be installed | No setup; starts when needed |
| Sign-ins | Sites you are already signed in to | None by default; turn on **Keep sign-ins** |
| Best for | Tasks that need your signed-in accounts | Tasks that should stay apart from your everyday browsing |

**Default routing**: a connected local browser comes first (the extension before remote debugging); when none is connected, DSH uses the DSH browser automatically.

- When the agent opens a URL with `set_value` on `new-tab`, the browser is chosen in that order; `dsh:new-tab` always opens it in the DSH browser.
- With **Main switches → Browser Use** turned off, no browser starts and web calls return `WCU_BROWSER_DISABLED`.
- In **Virtual machine** work mode, the browser runs inside the VM and does not connect to the extension on this PC.

## Browser extension (recommended)

With the **dsh-computer-use-win Browser Connector** installed, DSH can work directly in your Chrome or Edge. It reconnects by itself after the browser or DSH restarts, so you don't have to allow it again and again.

<p>
  <a href="https://microsoftedge.microsoft.com/addons/detail/jjoeekfcdjepbhjbkfaepdjoaihdnkga?hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-edge-en-dark.png"><img alt="Get it from Microsoft Edge Add-ons" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-edge-en-light.png" height="56"></picture></a>
  <a href="https://chromewebstore.google.com/detail/gkkafiaamdmjfffnegnineckhabkbmgp?hl=en"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-chrome-en-dark.png"><img alt="Get it from the Chrome Web Store" src="https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/diagrams/store-chrome-en-light.png" height="56"></picture></a>
</p>

### Install

1. Open **Settings → Computer Use → Web and browser**, click **Install extension** under **Your browser**, choose the browser, then click **Open extension store**. You can also copy the **Get DSH help with store installation** prompt and let DSH guide you step by step.
2. Install it in the store. For Edge, prefer Edge Add-ons; installing from the Chrome Web Store into Edge may first require allowing extensions from other stores.
3. Once installed, the settings page shows it as connected. If it is installed but not connected, click **Connection help** to check the browser profile and the extension switch.

| Store | Plugin version needed |
|---|---|
| Chrome Web Store / developer mode | 0.6.6 or later |
| Microsoft Edge Add-ons | 0.6.7 or later |

If the store won't open or the download fails, expand **Can't install the extension? See alternatives** and follow the steps to load the extension folder bundled with the plugin (`%USERPROFILE%\.dsh\dsh-computer-use-win\browser-extension`) in developer mode. When a plugin update brings a new extension version, a developer-mode install reloads itself while idle.

> **Note**: Recording workflows needs a recent extension. Extension 0.1.1 cannot record and returns `WORKFLOW_EXTENSION_UPDATE_REQUIRED`; update to the latest version (currently 0.1.2).

### Allowing tabs

- **Tabs DSH opens for a task** go into the blue "DSH" tab group automatically and need no approval.
- **Tabs you already have open**: the first time, switch to the tab, click the extension icon in the browser toolbar, check the site shown, then click **Allow this tab**.
- An approval covers only "this tab + this site origin". Moving to another site, closing the tab, or stopping, pausing or disconnecting means allowing it again.
- When your tabs are listed, query strings and fragments are removed from their URLs.

### What you see while it works

- While DSH works in a tab, the browser shows a bar below the address bar saying the extension started debugging this browser. The plugin lets go of the tab when the turn ends, and the bar disappears a few seconds later.
- A blue pointer on the page marks where DSH acts.
- Reading and writing cross-site iframes needs Chrome 125 or later.

### Stopping and disconnecting

- Click **Cancel** on the browser's debugging bar, or **Stop** in the extension menu: the rest of this turn's browser actions stop (`COMPUTER_USE_STOPPED_BY_USER`), and the next turn resumes as usual.
- Turn off **Let DSH control this browser** in the extension menu to disconnect; that browser profile stays paused after a restart.
- Turn off **Browser extension** in DSH settings, or remove the extension from the browser.

### Searching bookmarks, history and downloads

The extension can search bookmarks, browsing history, recently closed pages, top sites and downloads; each source asks the browser for its own permission. When DSH asks for a search, you can decline, or preview the results locally, tick up to ten, and click **Share selected**. A request expires after three minutes. Search is not available in private windows.

What the extension collects and sends is described in the [extension privacy notice](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-extension-privacy.md).

## Remote debugging

A fallback for when the extension can't be installed. Under **Your browser**, expand **Can't install the extension? See alternatives**, choose Chrome or Edge, and follow the steps to turn on remote debugging.

- The switch is off by default. **Every new connection must be allowed in the browser**; the plugin cannot remember that choice.
- One connection belongs to the whole plugin service and is shared by all chats while DSH runs. Restarting DSH, changing tool or browser settings, or updating the plugin means connecting again.
- While connected, the browser shows a notice that it is being controlled by automated test software. When the plugin ends, it only disconnects and does not close your browser.
- Other programs on this PC can also ask to control that browser; the browser asks you about them as well.

## DSH browser

A browser the plugin starts separately, fully apart from your everyday browsing.

- **A temporary blank profile by default**: no extensions, and none of your sign-ins, cookies or history.
- **Starts when needed, closes by itself**: it closes when DSH quits; a headless browser closes after 10 idle minutes and a visible one after 2 idle hours, and page activity extends the timer.
- **Easy to recognize**: the window frame is DSH blue; the tab DSH is working in shows a blue arrow icon; a small glowing arrow rests where DSH clicks on the page. It does not block clicks and does not appear in screenshots.
- **Leaves your mouse alone**: ordinary page actions do not move the system pointer. Chrome's JavaScript dialogs may come to the front briefly.
- With **Show window** off, the browser runs in the background without a window (headless).

### Which browser it uses

Choose under **Web and browser → DSH browser → Browser**:

| Option | How the plugin finds it |
|---|---|
| Default | The Windows default browser if it is Edge or Chrome; otherwise an installed Chrome or Edge |
| Edge, Chrome | The installed one |
| Firefox (experimental) | First checks whether the Windows default browser is in the Firefox family, then the programs registered in the registry |
| Custom | The program you enter; with no path, the same search as **Default** |

### Keep sign-ins

Off by default. When on, sites you sign in to in the DSH browser stay signed in.

- The first time a site needs a sign-in, the agent asks you to sign in once in that blue-framed window; **you type the password and verification code yourself**. If **Show window** is off, turn it on first.
- **Keep scope**:
  - **All sites** (default): every site you signed in to in the DSH browser stays signed in. The data is under `agent-browser` in the plugin data folder, one copy per browser.
  - **Selected sites**: only the HTTPS sites you list (up to 64) keep sign-ins; other sites open in a temporary profile. With an empty list, no site is kept.
- **Domain match**: Include subdomains (entering `github.com` also covers `gist.github.com`) or Exact domain only.
- **Sign-in data**: Isolated per site (one set per site, never shared; the safest) or Shared (sites on the list share one profile, which helps sign-in redirects). For sites that rely on third-party single sign-on (OAuth / SSO), choose Shared (0.6.10+), or use **All sites** or the local browser extension instead.
- Turning the switch off or removing a site from the list **does not delete** saved sign-in data. To clear it, use **Clear data** / **Clear all** on the settings page, or delete the folder by hand after quitting DSH.
- With Edge, Edge signs this profile in with the Microsoft account on Windows automatically, so Microsoft's own sites start out signed in. Choose Chrome if you don't want that.

> **Note**: Keeping sign-ins means DSH acts on those sites as you; text on a page may try to steer the agent; and the sign-in data sits in a local folder that other programs under the same Windows account can read. Keep only the sites you need.

When several DSH sessions use the same kept profile, they share one browser through a private Windows named pipe, and the last session to exit closes it properly and saves cookies. If sessions disagree on **Show window**, you get a conflict (`BROWSER_VISIBILITY_CONFLICT`); end the old session or make the settings match, then try again.

## Firefox family (experimental)

Firefox and its forks (such as Iceweasel) are driven through WebDriver BiDi.

- A Firefox started by the plugin **runs only in the background** (headless); choosing Firefox turns off **Show window** on the settings page. Choose Chrome or Edge when you need a window or a manual sign-in.
- It does not support the blue status cues, visible sign-in, sharing between sessions, or per-site allowlist isolation (an allowlist returns `BROWSER_SIGNIN_ALLOWLIST_UNSUPPORTED_IN_FIREFOX`).
- You can also connect a Firefox you started yourself: start it with a dedicated automation profile and `--remote-debugging-port`, then set the `WCU_BROWSER_BIDI_URL` environment variable, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables).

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

## Portable browsers and custom paths

Portable browsers are not registered with Windows. Choose **Custom** and enter the full path of the browser program (.exe), for example `D:\Iceweasel\App\Iceweasel.exe`; both the Firefox and Chromium families work.

Click **Check** next to the path and the plugin starts the browser once in the background with a temporary profile (waiting up to 20 seconds). On success it shows ready; on failure it states the reason and what to do. Without the settings page, you can set the `WCU_BROWSER_EXE` environment variable instead. Details are in the repository document [How the browser is found and what to do when it won't start](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/browser-setup.md) (Chinese).

## Running in WSL

When `dsh web` runs inside WSL (0.6.9+):

- The DSH browser uses a Linux Chrome, Chromium or Edge already installed in WSL; no browser is installed for you.
- Showing a window needs WSLg; otherwise it returns `BROWSER_DISPLAY_UNAVAILABLE`, and you can turn off **Show window** to run headless.
- Keeping sign-ins is not supported yet (`BROWSER_KEPT_PROFILE_UNSUPPORTED_IN_WSL`).
- The browser extension connects only to the Windows DSH Desktop. Remote debugging works only in WSL's `mirrored` networking mode; `nat` mode reports that it cannot connect.

## How web actions behave

- Browser actions show no screen-edge glow or banner and do not take Esc. **To stop a web task, use the stop button in DSH.**
- Page text may contain instructions aimed at AI. The plugin adds a prompt-injection reminder at the top of the page outline, but stay alert on unfamiliar sites, see [Safety and Privacy](Safety-and-Privacy).
- If a page has not finished loading within 15 seconds, the tab keeps loading and the tool returns `stillLoading` instead of failing.
- Steps a page can do go through the browser; the browser toolbar and native dialogs fall back to UI Automation, then to screenshots, OCR and coordinates.

## Related pages

[Settings Guide](Settings-Guide#web-and-browser) · [Safety and Privacy](Safety-and-Privacy) · [Troubleshooting](Troubleshooting#browser) · [Error Codes](Error-Codes#browser)
