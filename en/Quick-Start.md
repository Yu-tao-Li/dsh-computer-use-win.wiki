[简体中文](快速开始) | **English**

Install **Computer Use Win** (`v0.7.3`) in about five minutes and let **DeepSeek Harness** (DSH) finish its first computer-use task. The official site [computeruse.win](https://computeruse.win/) also provides illustrated guides and a client config generator. Beyond **DeepSeek Harness** (DSH Desktop), the same package runs as a local `stdio` MCP server (`wcu-mcp`) for **22 preset Windows AI harnesses and any MCP client**—including **Antigravity**, **OpenClaw**, **Cursor**, **WorkBuddy**, **TRAE**, and **Qoder**; see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables). Other installation methods, updates, and uninstalling are in [Installation and Updates](Installation-and-Updates).

## Before you start

| You need | Notes |
|---|---|
| A Windows PC | Windows 10 or Windows 11 |
| DSH Desktop (or another AI client) | Installed and able to chat. Standalone Windows AI harnesses such as Antigravity require Node.js 22 or newer |
| Runtime | Nothing extra for DSH Desktop: the desktop backend uses built-in Windows PowerShell 5.1, and DSH Desktop ships its own Node.js |
| A browser (optional) | Edge, Chrome, or Firefox 142+ for the Computer Use Win Browser Connector extension |

## Step 1: Install the plugin

1. Right-click the DSH icon in the taskbar tray and choose **Open DSH Terminal**.
2. Run:

   ```powershell
   dsh plugin --profile desktop add dsh-computer-use-win
   ```

You can also search for `dsh-computer-use-win` in the plugin market in DSH settings.

> **Using with other Windows AI harnesses:** If you use **Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder**, or another local `stdio` MCP client, you do not need DSH Desktop first. Run `npm install -g dsh-computer-use-win@0.7.3` (or `npm install -g dsh-computer-use-win`) to get `wcu-mcp`, `wcu-settings`, and `wcu-install` in one package; see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables) or [Installation and Updates](Installation-and-Updates#using-in-other-ai-clients-optional).

## Step 2: Restart DSH completely

Right-click the tray icon again, choose **Quit**, then open DSH Desktop again.

> **Note**: Closing the window does not load the new plugin. DSH keeps running in the tray with the old process.

## Step 3 (recommended): Install the browser extension

With **Computer Use Win Browser Connector** installed, web tasks run in your own Edge, Chrome, or Firefox 142+ first and keep the sign-ins you already have:

- Edge: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/jjoeekfcdjepbhjbkfaepdjoaihdnkga?hl=en) (`0.2.0` is live)
- Chrome (works for Edge and Brave too): [Chrome Web Store](https://chromewebstore.google.com/detail/gkkafiaamdmjfffnegnineckhabkbmgp?hl=en) (`0.2.0` is live)
- Firefox 142+: [Firefox Add-ons (Mozilla AMO)](https://addons.mozilla.org/firefox/addon/computer-use-win/) (`0.2.1` is live, Gecko ID `computer-use-win@computeruse.win`; Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) also available for offline install)

> **Extension version and browser scope:**
> - **Edge Add-ons** and **Chrome Web Store** serve **`0.2.0`** now while rolling out **`0.2.1`** automatically after store review (`0.2.0` stays compatible with `v0.7.3`; offline Chromium ZIP is available at `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`). If an older `0.1.2` install is still present, update to `0.2.0+` for 3-tier access modes, the 4-tab side panel, multi-client Broker reuse, and task-scoped tab borrowing (see [Installation and Updates](Installation-and-Updates#browser-connector-extension-012-to-020)).
> - **Firefox 142+** MV3 add-on **`0.2.1`** (`computer-use-win@computeruse.win`) is **live on [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/computer-use-win/)** (also installable offline via the Mozilla-signed [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi); unsigned ZIP / `about:debugging` is for temporary debugging only; `v0.7.3` detects official non-default drive installs automatically `#246`/`#247`). It provides a 3-tab sidebar (**Live Tasks / Library / Access & Diagnostics**, no Demo recording) and is separate from the Dedicated DSH browser's experimental headless Firefox WebDriver BiDi mode.

After installing, click the extension icon in the browser toolbar and turn on **Allow AI clients to control this browser**. The status shows **Connected** once it is connected.

It also works without the extension: when no local browser is connected, DSH starts its own separate **Dedicated DSH browser** (a window with a blue frame). See [Browser Use](Browser-Use).

## Step 4: Verify loading, run Connection diagnostics, and pick an engine

1. Open **Settings → Computer Use** in DSH (the item with the monochrome outline repository icon on the left). When the title shows the plugin version (`v0.7.3`), the plugin is loaded.
2. Check the persistent **Service status** bar at the top of Settings and click **Show details** to run 4-layer **Connection diagnostics** (**1. Desktop service & permissions**, **2. Local extension connection**, **3. Browser extension connection**, **4. Tab status**), or run `/wincu doctor` in chat (uses zero model tokens).

> **DSH `0.3.0-rc.3`–`0.3.0-rc.5` engine choice and mode note:**
> - DSH `0.3.0-rc.3` through `0.3.0-rc.5` enable built-in Computer Use by default. In each chat, **CUWin Plugin** and **DSH Official** are **strictly mutually exclusive (choose one per chat)** and never run at the same time.
> - The neutral composer button beside the message box is shown by default so you can switch between **CUWin Plugin** (with separate Desktop and Browser toggles) and **DSH Official** at any time without modifying official config. You can hide it via **Hide composer button…** in its menu and restore it under **Settings → Computer Use → Main switches → Show control button in chat**. **New chat** defaults to **Last used** (or switch to **Always off**).
> - DSH `0.3.0`'s (`0.3.0-rc.3`–`0.3.0-rc.5`) built-in **Chat** preset allows web search only; switch to a standard or agent mode to use Computer Use.

You can also say in a new chat:

> Use computer use's health check to look at the environment and tell me the result.

`health` reports whether UI Automation, screenshots, input, and browser control are available.

## Step 5: Give it a first task

Start a new chat and try:

> Type "Meeting notes" in Notepad, then read the text back to confirm it was written.

> In the open Calculator, compute 25 × 4 and read the result.

> Open the browser, search for "Windows UI Automation", confirm that results appear, and summarize the key points.

While it works you will see:

- the **task list** at the bottom of the chat, showing which step DSH is on (and an inline handoff card when login or verification is needed);
- the semi-transparent **progress overlay** in a corner of the screen (you can click through it when locked);
- when DSH borrows the mouse and keyboard, a softer glow on the screen edges, a compact takeover capsule, and the DSH pointer.

When the turn ends, the task list folds into a **step summary**. Expand it to check each step and local screenshots, or click **Copy troubleshooting summary**, **Create workflow draft**, or **Export Replay Report** (a self-contained offline HTML report).

## Stop or pause at any time

- During foreground desktop actions, press **Esc** (or the extra stop shortcut you set) to stop the turn at once.
- To pause and take over temporarily, click **Pause and take over**, press **Pause**, hover over the overlay pause zone for 300 ms, or type `/wincu pause`; once done, click **I'm done, continue** or type `/wincu resume`.
- Web pages, reading the screen, and background actions do not use Esc. To stop them, click DSH's own **Stop** button (or **Stop all actions in this browser** in the extension).
- Other ways to stop are in [Safety and Privacy](Safety-and-Privacy#stop-at-any-time).

## Next steps

- Per-chat engine switching, `/wincu` commands, human handoffs, and task tips: [Usage Guide](Usage-Guide)
- Adjust desktop mode, browsers, and the progress overlay: [Settings Guide](Settings-Guide)
- Work in an isolated environment: [Work Modes and VMs](Work-Modes-and-VMs)
- Connect Antigravity, OpenClaw, Cursor, WorkBuddy, TRAE, Qoder, and any other Windows MCP client: [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables)
- Having trouble: [FAQ](FAQ) · [Troubleshooting](Troubleshooting) · [computeruse.win](https://computeruse.win/)
