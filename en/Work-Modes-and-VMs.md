[简体中文](工作方式与虚拟机) | **English**

DSH can work in the background on your desktop, take over the foreground, or work inside a virtual machine. Switch under **Settings → Computer Use → Work mode**; it takes effect immediately without a restart.

## Three work modes

| | Low disruption (default) | Foreground | Virtual machine |
|---|---|---|---|
| Best when | You keep using the PC | You step away from the PC | You want isolation and to leave this PC alone |
| Windows | Apps DSH opens go to an invisible hidden desktop | DSH keeps its working window in front | Inside the VM's or remote Windows' desktop |
| Mouse and keyboard | UI Automation in the background first; real input is borrowed briefly and given back | Used directly, without waiting for you or restoring after each step | The VM's own |
| Speed and stability | Slower than Foreground; sometimes waits for you | Fastest and steadiest; menus are not interrupted | Depends on the VM |
| Cues | From the first time a turn uses the real mouse or keyboard | A banner at the top says DSH is working in the foreground and asks you not to touch the mouse and keyboard | Stop with DSH's stop button on the host |

In Low disruption and Foreground, web tasks go through the browser lane first and run in background tabs, see [Browser Use](Browser-Use). In Virtual machine mode, the browser also runs inside the VM.

## Low disruption

### Hidden desktop

Apps DSH opens with `launch_app` go to an invisible hidden desktop in your current Windows session. They keep your account, file permissions, installed software and DSH's environment, but they do not pop up in front of you. `list_windows` marks those windows `desktop:"background"`.

Apps on the hidden desktop only take UI Automation and window messages. Coordinate clicks, drags, system key chords, clipboard paste and full-screen captures cannot reach them; such calls return `WCU_BACKGROUND_DESKTOP_LIMIT`.

- If an app such as Word or Excel needs real input to edit or save, keep the unsaved work in the background window, open a separate copy on your desktop with `desktop:"current"`, then check the file that was actually saved.
- Shortcuts, Store apps and installed apps opened by name can only open on your desktop.
- A single-instance app already running on your desktop opens its new window on your desktop.
- Ordinary settings changes and plugin reconnects keep the apps on the hidden desktop. **Choosing Virtual machine or quitting DSH closes them, and unsaved work is lost.**

### Borrowing the mouse and keyboard

Steps the background cannot do (shortcuts, drags, drawing, apps that only accept real input) borrow your mouse and keyboard right away, without waiting for you to stop: the window DSH works on comes to the front briefly, and afterwards the window and the pointer go back where they were.

- Keys you press and clicks you make during that moment are held and replayed to your window afterwards; nothing is lost and nothing lands in DSH's window.
- Esc still stops DSH.
- If a menu or dialog DSH opened stays in front and you keep typing, the window is given back to you first and your typing goes to your own window.
- Low disruption never keeps a window pinned in front.

It waits only when interrupting would break what you are doing:

| You are… | What DSH does |
|---|---|
| Holding a key or mouse button (for example, dragging) | Waits for you to let go; after 10 seconds it sends nothing for this step and returns `WCU_USER_INPUT_HELD` |
| Typing with an input method whose text is not committed yet (pinyin) | Waits up to 5 seconds |
| Using a full-screen app (a full-screen game, a slideshow) | Waits for you to leave full screen; after 20 seconds it sends nothing for this step and returns `WCU_USER_FULLSCREEN` |

These two errors affect only the step that needs real input; element actions still work.

### Background element actions

Element actions that can run in the background do not move the mouse or take the foreground: `BM_CLICK` for Win32 buttons, `EM_REPLACESEL` for input boxes, `WM_VSCROLL` for controls with scroll bars, and UI Automation for other controls. A few apps bring themselves to the front or move the mouse during a UI Automation call; the plugin gives them back right away. Pasted text stays out of Windows clipboard history (Win+V), and the previous clipboard is restored after pasting.

## Foreground

For when you step away from the PC. DSH keeps its working window in front and uses the mouse and keyboard directly, without waiting for you or restoring after each step, so it is the fastest and steadiest mode.

- A banner at the top of the screen says DSH is working in the foreground and asks you not to touch the mouse and keyboard; press Esc to stop at any time.
- With **Shrink DSH** on (the default), the DSH main window shrinks to the top-right corner the first time a turn uses the mouse or keyboard, and is restored afterwards, see [Settings Guide](Settings-Guide#takeover-cues-and-stopping).
- During the turn, the Windows pointer turns into the DSH triangle; your pointer scheme comes back when the turn ends, is stopped or the plugin exits.

## Virtual machine

With **Virtual machine**, browser, screenshot, mouse and keyboard actions all run in the chosen system. Screenshots are copied back to the host; apps read and write the VM's files and use the software installed there. To work on files from the host, copy or share them into the VM first.

### Choosing a connection

| | Hyper-V | Windows Sandbox (WSB) | VirtualBox (local) | Remote Windows (WinRM, experimental) |
|---|---|---|---|---|
| Windows edition | Pro, Enterprise, Education | Pro, Enterprise, Education | Home works too | Home works too |
| Target | A local Hyper-V VM | A temporary clean desktop | A local VirtualBox 7.2+ VM | Windows in VMware or VirtualBox, or another PC on the network |
| Needs an account and password | Yes | No | Yes | Yes |
| Node.js 22+ installed on | The VM | This PC (mapped read-only into the sandbox) | The VM | The target |
| Keeps changes | Yes | No, cleared when the sandbox closes | Yes | Yes |
| Special requirement | Your account in Hyper-V Administrators | Only one sandbox at a time | Guest Additions | WinRM on the target; this PC trusts the target address |

With **Virtual machine** selected, the settings page first checks this PC read-only for the chosen connection. On Windows Home, or when Hyper-V is not turned on, it says so and offers to switch to another connection in one click. Each connection's setup steps begin with **Recommended: let DSH do it**: copy it into a new chat and DSH checks each step, fills in what is missing, and asks you before anything that needs administrator rights or a restart.

> **Note**: You enter accounts and passwords in a Windows credential prompt. They are encrypted by Windows for the current local Windows account only, and **Restore defaults** does not remove them.

### Hyper-V

One-time setup:

1. **Turn on Hyper-V**: tick Hyper-V in "Turn Windows features on or off", then restart.
2. **Allow your account to manage Hyper-V**: open PowerShell as administrator, run the command below, then sign out and back in.

   ```powershell
   Add-LocalGroupMember -SID S-1-5-32-578 -Member (whoami)
   ```

   When DSH does not run as administrator, only members of the Hyper-V Administrators group can query and connect to VMs. The command names the group by SID, so it works in any Windows language.
3. **Prepare the VM**: create a Windows 10 or 11 VM in Hyper-V Manager and install Node.js 22 or newer inside it.
4. **Sign in to the desktop**: sign in to the VM's desktop with your Windows account and stay signed in. You can close Hyper-V's preview window.
5. **Enter the VM name**: exactly as Hyper-V Manager shows it, then press Enter. Until then, DSH keeps its previous work mode.
6. **Configure connection**: click **Configure connection** and enter the user name and password (not the PIN) of the account from step 4.

**Configure connection** signs in to the VM, checks for a desktop signed in with that account and for Node.js 22+, and tells you which step to fix. If the credentials work but the desktop sign-in or Node.js is missing, the credentials are already saved; fix that step and click **Configure connection** again.

When the VM is off or saved, DSH starts it when needed; in other states it returns `WCU_HYPERV_VM_UNAVAILABLE`. With no signed-in desktop in the VM, it returns `WCU_HYPERV_DESKTOP_REQUIRED`.

### Windows Sandbox (WSB)

For a temporary clean desktop without building your own VM. No account, password or kept sign-in needed.

1. **Turn on Windows Sandbox**: tick **Windows Sandbox** (`Containers-DisposableClientVM`) in "Turn Windows features on or off", then restart. The first time you open the sandbox from the Start menu, Windows may download its client from the Microsoft Store; close the window once the sandbox desktop appears.
2. **Install Node.js 22+ on this PC**: the sandbox maps this PC's Node.js and the plugin's runtime files read-only, so nothing is installed inside it.
3. **Check readiness**: click **Check readiness**; no name or address is needed.

DSH starts the sandbox the first time a desktop tool is called in it. **Closing the sandbox discards every change inside it**, so save files you need to the host first. If another sandbox is already running, DSH asks you to try again later (`WCU_WSB_ALREADY_RUNNING`).

### VirtualBox (local)

Works on Windows Home, without a guest IP, port forwarding or WinRM.

1. Start the guest, install Oracle **Guest Additions** and Node.js 22 or newer, and sign in to the Windows desktop to control.
2. Back on the settings page, refresh the list under **Work mode → Virtual machine → VirtualBox (local)** and pick the VM (selecting it saves it).
3. Click **Configure connection** and enter the account and password you signed in to the guest with.

The connection uses VirtualBox 7.2 Guest Control and finds the VM by ID, so renaming the VM keeps your choice. Shutting down the guest or signing out of that desktop interrupts control; sign in to the same account again to reconnect.

### Remote Windows (WinRM, experimental)

For Windows Home, Windows VMs in VMware or VirtualBox, or another Windows PC on the same network.

> **Note**: This is experimental and has not yet been run end to end on a real VMware or VirtualBox VM. Please report problems in [#101](https://github.com/Yu-tao-Li/dsh-computer-use-win/issues/101).

1. **Turn on WinRM on the target**: in an administrator PowerShell on the target, run

   ```powershell
   Enable-PSRemoting -Force -SkipNetworkProfileCheck
   ```

2. **Check the target's desktop and Node.js**: the target must keep a signed-in, unlocked desktop session and have Node.js 22 or newer.
3. **Enter the target address**: a host name, an IP, or `IP:port`.
   - VMware (NAT or bridged): usually the VM's IP.
   - VirtualBox with host-only or bridged networking: the VM's IP.
   - VirtualBox with NAT: add a port-forwarding rule in the VM's network settings, for example host `127.0.0.1` port `55985` to the VM's port `5985`, then enter `127.0.0.1:55985`.
4. **Turn on the WinRM client here and trust the target**: when this PC and the target are not in the same domain, run this in an administrator PowerShell on this PC (replace `<address>` with the target address):

   ```powershell
   Start-Service WinRM; Set-Item WSMan:\localhost\Client\TrustedHosts -Value '<address>' -Concatenate -Force
   ```

   If it later says the local WinRM service is not running after a restart, start it again, or set the "Windows Remote Management" service to start automatically.
5. **Connect and save the credentials**: follow the settings page and enter the target's user name and password in the Windows credential prompt.

If the credentials are right but you still get "access denied", check `(Get-PSSessionConfiguration -Name Microsoft.PowerShell).Permission` in an administrator PowerShell on the target. If the endpoint allows Remote Management Users, add the dedicated account that is signed in to the target desktop to that group and try again. Windows may filter out administrator rights for local administrators signing in remotely, so check the endpoint permissions even when the account is a local administrator.

### While working in a VM

- To stop, use DSH's stop button on the host.
- When connecting, signing in or starting fails, the turn pauses; error codes are explained in [Error Codes](Error-Codes#virtual-machines).
- To return to this PC, choose **Low disruption** or **Foreground** under **Work mode**.
- In Virtual machine mode, **Local icon detection** needs its Python environment inside the guest.

## Related pages

[Settings Guide](Settings-Guide) · [Safety and Privacy](Safety-and-Privacy) · [Troubleshooting](Troubleshooting) · [Error Codes](Error-Codes)
