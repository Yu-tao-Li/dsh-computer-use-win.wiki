[简体中文](快速开始) | **English**

Install the plugin in about five minutes and let DSH finish its first computer-use task. Other ways to install, updates and uninstalling are in [Installation and Updates](Installation-and-Updates).

## Before you start

| You need | Notes |
|---|---|
| A Windows PC | Windows 10 or Windows 11 |
| DSH Desktop | Installed and able to chat |
| Runtime | Nothing extra: the desktop backend uses the built-in Windows PowerShell 5.1, and DSH Desktop ships its own Node.js |
| A browser (optional) | Edge or Chrome, for the companion browser extension |

## Step 1: Install the plugin

1. Right-click the DSH icon in the taskbar tray and choose **Open DSH Terminal**.
2. Run:

   ```powershell
   dsh plugin --profile desktop add dsh-computer-use-win
   ```

You can also search for `dsh-computer-use-win` in the plugin market in DSH settings.

## Step 2: Restart DSH completely

Right-click the tray icon again, choose **Quit**, then open DSH Desktop again.

> **Note**: Closing the window does not load the new plugin. DSH keeps running in the tray with the old process.

## Step 3 (recommended): Install the browser extension

With the **dsh-computer-use-win Browser Connector** installed, web tasks run in your own Edge or Chrome first and keep the sign-ins you already have:

- Edge: [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/jjoeekfcdjepbhjbkfaepdjoaihdnkga?hl=en)
- Chrome (works for Edge too): [Chrome Web Store](https://chromewebstore.google.com/detail/gkkafiaamdmjfffnegnineckhabkbmgp?hl=en)

After installing, click the extension icon in the browser toolbar and turn on **Let DSH control this browser**. The menu shows **Connected to DSH** once it is connected.

It also works without the extension: when no local browser is connected, DSH starts its own separate **DSH browser** (a window with a blue frame). See [Browser Use](Browser-Use).

## Step 4: Check that the plugin is loaded

Open **Settings → Computer Use** in DSH (the item with a mouse icon on the left). If the title shows the plugin version, the plugin is loaded.

You can also say in a new chat:

> Use computer use's health check to look at the environment and tell me the result.

`health` reports whether UI Automation, screenshots and input are available.

## Step 5: Give it a first task

Start a new chat and try:

> Type "Meeting notes" in Notepad, then read the text back to confirm it was written.

> In the open Calculator, compute 25 × 4 and read the result.

> Open the browser, search for "Windows UI Automation", confirm that results appear, and summarize the key points.

While it works you will see:

- the **task list** at the bottom of the chat, showing which step DSH is on;
- the semi-transparent **progress overlay** in a corner of the screen, which clicks pass through;
- when DSH borrows the mouse and keyboard, a glow on the screen edges, a banner and the DSH pointer.

When the turn ends, the task list folds into a **step summary**. Expand it to check each step, and click **View screenshot** to open the local screenshots.

## Stop at any time

- While DSH uses your mouse and keyboard, press **Esc** (or the extra stop key you set) to stop the turn at once.
- Web pages, reading the screen and background actions do not use Esc. To stop them, click DSH's own **Stop** button.
- Other ways to stop are in [Safety and Privacy](Safety-and-Privacy#stop-at-any-time).

## Next steps

- Make tasks more reliable: [Usage Guide](Usage-Guide)
- Adjust disruption, browsers and the overlay: [Settings Guide](Settings-Guide)
- Work in an isolated environment: [Work Modes and VMs](Work-Modes-and-VMs)
- Having trouble: [FAQ](FAQ) · [Troubleshooting](Troubleshooting)
