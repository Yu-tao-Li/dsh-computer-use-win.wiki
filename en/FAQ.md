[简体中文](常见问题) | **English**

For specific errors, see [Troubleshooting](Troubleshooting) and [Error Codes](Error-Codes).

## Basics

### What does this plugin do?

It lets DeepSeek Harness (DSH) see and operate your Windows desktop apps and web pages: read the UI, click, type, switch windows and fill in web forms, checking the result after each step. The plugin is open source under the MIT license and adapted from [cgissing/windows-computer-use](https://github.com/cgissing/windows-computer-use).

### How is it different from DSH's official Computer Use?

They take different technical approaches with different focuses; neither is simply better. The maintainer put together a detailed comparison table in [discussion #175](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/175) (Chinese), and you are welcome to add your experience there. According to that comparison, this plugin is Windows-only and focuses on reliability, low disruption and safety for tasks that mix web pages and local software: two browser lanes (the browser extension plus the DSH browser), UI Automation plus OCR and optional icon detection, a hidden desktop and several kinds of VM isolation, and saved workflows and learning.

### Which systems are supported?

Only the Windows desktop. When `dsh web` runs inside WSL, the plugin can reach Windows `powershell.exe` through WSL interop to drive the desktop, see [Browser Use](Browser-Use#running-in-wsl). macOS is not supported.

### Do I need to install Node.js separately?

Not with DSH Desktop, which ships its own runtime. You need Node.js 22 or newer:

- for `dsh web`, on this PC;
- for Hyper-V, VirtualBox or remote Windows, inside the VM or on the target;
- for Windows Sandbox, on this PC (it is mapped read-only into the sandbox).

### Does the plugin cost anything?

The plugin is free and open source. Model usage costs depend on the model service you configured in DSH.

## Using it

### Can I keep using my PC while DSH works?

Yes. The default **Low disruption** mode does most actions in the background with UI Automation and borrows the real mouse and keyboard only for steps that need them, then gives the window and pointer back; keys you press meanwhile are held and replayed. When you step away, you can switch to the faster **Foreground** mode. See [Work Modes and VMs](Work-Modes-and-VMs).

### How do I stop it?

Press Esc, click the stop button in DSH, or rest the mouse in the top-left corner of the screen. Web actions need DSH's stop button. See [Stop at any time](Safety-and-Privacy#stop-at-any-time).

### Which apps can it operate?

The plugin mainly reads and operates controls through Windows UI Automation (UIA), which most apps support:

| App type | How well it works |
|---|---|
| Win32, WinForms, WPF | Clear controls; the most reliable |
| UWP, WinUI (such as Calculator) | Rich controls; targeting by window handle is more reliable |
| Electron and Chromium-based apps | Page controls can be read; the tree may be deep and slower |
| Canvases, games, PDF readers | Few controls; it uses screenshots, OCR and coordinates instead |

Apps running as administrator and UAC prompts are out of reach. See the repository document [App Technology Matrix](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/wiki/app-technology-matrix.md).

### Can it use sites I'm already signed in to?

Yes. Install the Browser Connector in Chrome or Edge, and DSH can work in your browser; it asks for your permission before acting on tabs you already have open. You can also turn on **Keep sign-ins** for the DSH browser and sign in once yourself. See [Browser Use](Browser-Use).

### Is Firefox supported?

Experimentally. It runs only in the background (headless) and does not support keeping sign-ins for selected sites. Use Chrome or Edge when you need a window or a manual sign-in.

### Are multiple monitors and high DPI supported?

Yes. Coordinates are always physical pixels of the target desktop; monitors to the left of or above the primary one can have negative coordinates; when monitors use different scaling, each is converted separately.

### Can it work in a VM? What about Windows Home?

Yes. Pro, Enterprise and Education can use Hyper-V or Windows Sandbox; Home can use a local VirtualBox or remote Windows (WinRM, experimental). See [Work Modes and VMs](Work-Modes-and-VMs#virtual-machine).

### Can I save common procedures and reuse them?

Yes. After a run works, ask DSH to save it as a workflow, or record it once in the browser. DSH can also write down what worked and use it next time. See [Workflows and Learning](Workflows-and-Learning).

## Performance and cost

### Do the tools take up a lot of context?

You can choose a tool loading preset. Tool definition sizes measured on 0.6.11:

| Preset | Tools | Tool definitions (UTF-16 characters) |
|---|---|---|
| All (default) | 26 | 34,833 |
| Lite | 12 | 17,784 |
| Lazy | 1 | 703 |

Lazy saves the most context, but tools have to be loaded during the task; on 0.6.5 the same task took about 30% longer than with All. See [Tools Reference](Tools-Reference#loading-presets).

### Will screenshots flood the chat?

No. Screenshots come back as local PNG file paths. The Lazy preset also applies a 64 KiB observation budget by default, which limits the size of each read.

## Privacy and safety

### Where does my screen content go?

Reading the UI, OCR, icon detection, screenshots and input all happen on the Windows you chose, and the results go to DSH. Whether they are sent to a remote model depends on the model service you configured in DSH. See [Safety and Privacy](Safety-and-Privacy#data-and-privacy).

### Could DSH pay for or delete something on its own?

Launching programs with arguments, reading local files, connecting to an existing browser and similar actions need your approval in DSH; acting on tabs you already have open needs your permission in the browser. But the plugin **cannot tell whether an ordinary button on a web page pays or deletes**; for those steps, the model follows the rule of asking you first. Say in the prompt which steps need your confirmation, or do risky tasks in a sandbox. See [Two layers of confirmation](Safety-and-Privacy#two-layers-of-confirmation).

### Are passwords recorded?

Not deliberately. When reading pages, password, code and card fields return only their length; workflows and learning records do not keep typed content; the diagnostics file keeps only the length of typed text. Type passwords and codes yourself when signing in.

## Other

### Can I use it without DSH?

Yes. The plugin is an MCP server, so other MCP clients can use it, see [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables). Running standalone, there is no DSH settings page or approval UI, and sensitive actions are refused by default.

### Is PowerShell 7 supported?

By default the plugin runs the desktop backend on the built-in Windows PowerShell 5.1, where OCR is tested and works. CI runs the tests under both PowerShell 5.1 and PowerShell 7, but OCR under PowerShell 7 is currently covered only by protocol tests.

### How do I suggest something or report a problem?

- Feature ideas: [Ideas discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/ideas)
- Questions: [Q&A discussions](https://github.com/Yu-tao-Li/dsh-computer-use-win/discussions/categories/q-a)
- Problems: read [Reporting Issues](Reporting-Issues) first, then [open an issue](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/new)
