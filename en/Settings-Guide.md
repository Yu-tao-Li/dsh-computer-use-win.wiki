[简体中文](设置详解) | **English**

Every option on **Settings → Computer Use**, card by card, with defaults and when to use it. The repository document [Computer Use settings](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/computer-use-settings.md) has the full behavior of each option.

![Computer Use settings overview](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-overview-hd-en.png)

## Page layout

Open DSH **Settings** and click **Computer Use** (the item with a mouse icon) on the left. The page has six cards from top to bottom: **Main switches → Work mode → Web and browser → Takeover cues and stopping → Updates → Advanced**.

- **Changes save automatically**; there is no Save button. An action that is running is not affected: the page says the change takes effect after the current action. Browser-related changes also close an open DSH browser.
- Each option's details sit behind an `ⓘ` icon; hover or click it to read them.
- To the right of the title are **Check for updates** and **Report a problem** (exports a diagnostics TXT, see [Reporting Issues](Reporting-Issues)).
- **Restore defaults** at the bottom right: after you confirm, it clears the values you changed instead of writing the defaults again, so future default changes still reach you. It is greyed out when nothing differs from the defaults. Saved VM credentials, site sign-ins and per-chat choices are not affected.

The "Key" column below is the field name in the configuration, which also appears in the diagnostics TXT.

## Main switches

| Option | Default | Key | Notes |
|---|---|---|---|
| Desktop control | On | `computerUseEnabled` | When off, the desktop-only tools (`launch_app`, `ocr`, `move_window`) are hidden, and the PowerShell desktop backend, the takeover helper and VMs are not started; only the browser lane remains. The work mode, takeover cue and stop key settings below are disabled but keep their values. |
| Browser Use | On | `browserEnabled` | When off, tools no longer accept `browserTab`, no browser process starts, and web calls return `WCU_BROWSER_DISABLED`. |
| Chat switch | Hidden | `showChatControls`, `chatDefault` | **Hidden**, **Default on** or **Default off**. When shown, a switch appears next to the input box, and the `/wincu` command is available, see [Usage Guide](Usage-Guide#per-chat-control). A capability turned off globally cannot be turned on in a chat. |
| Prefer web controls | On | `browserFirst` | Steps a page can do go through the browser lane first; native apps and the browser toolbar fall back to UI Automation, then to screenshots, OCR and coordinates. |

## Work mode

| Option | Default | Key | Notes |
|---|---|---|---|
| Work mode | Low disruption | `desktopTarget` | Low disruption (`quiet`), Foreground (`fast`) or Virtual machine (`hyperv`). The differences and how to choose are in [Work Modes and VMs](Work-Modes-and-VMs). |
| Connection | Hyper-V | `vmBackend` | Shown with **Virtual machine**: Hyper-V, Windows Sandbox (WSB), VirtualBox (local), Remote Windows (WinRM, experimental). |
| Tool loading | All (26 tools) | `toolPreset`, `enabledTools` | All, Lite (12 tools), Lazy (1 tool, the rest on demand) or Custom (pick tools or groups). See [Tools Reference](Tools-Reference#loading-presets). |

Switching presets keeps your custom list. The agent cannot turn back on a tool you turned off.

## Web and browser

![Web and browser settings](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-browser-hd-en.png)

### Your browser (recommended)

| Option | Default | Key | Notes |
|---|---|---|---|
| Browser extension | On | `browserExtension` | Takes effect once the **dsh-computer-use-win Browser Connector** is installed in Chrome or Edge; web tasks then run in your own browser first. The card shows where the extension is installed and whether it is connected. |
| Remote debugging | Off | `browserAttachUser`, `browserAttachApp` | Under **Can't install the extension? See alternatives**, as a fallback. Every new connection must be allowed in the browser. |

### DSH browser

| Option | Default | Key | Notes |
|---|---|---|---|
| Browser | Default | `browserApp` | Default (follows the Windows default browser; when that is not Edge or Chrome, uses an installed Chrome or Edge), Edge, Chrome, Firefox (experimental) or Custom. |
| Browser path | Empty | `browserPath` | With **Custom**, the full path of the browser program. **Check** beside it starts the browser once in the background and explains the result. |
| Show window | On | `browserVisible` | When off, the browser runs in the background without a window (headless). |
| Keep sign-ins | Off | `browserSignIn` | When on, sites you signed in to in the DSH browser stay signed in. |
| Keep scope | All sites | `browserSignInMode` | All sites (`all`) or Selected sites (`allowlist`). |
| Site list | Empty | `browserSignInSites` | Shown with **Selected sites**; up to 64 HTTPS domains. Removing a site keeps its data on this PC. |
| Domain match | Include subdomains | `browserSignInMatch` | Include subdomains (`subdomains`) or Exact domain only (`exact`). |
| Sign-in data | Isolated per site | `browserSignInIsolation` | Isolated per site (`isolated`): one set of sign-in data per site, never shared. Shared (`shared`): sites on the list share one browser profile, which helps sign-in redirects and reusing sign-ins; data is cleared as a group. |

How to use these options and their risks are in [Browser Use](Browser-Use#dsh-browser).

## Takeover cues and stopping

![Takeover cues and stopping settings](https://raw.githubusercontent.com/Yu-tao-Li/dsh-computer-use-win/main/assets/desktop-settings-controls-hd-en.png)

| Option | Default | Key | Notes |
|---|---|---|---|
| Edges and banner | On | `indicatorEnabled` | While DSH uses the mouse and keyboard, the screen edges glow and a banner appears. The banner follows the Windows light or dark mode and the DSH language. |
| Highlight pointer | On | `cursorIndicatorEnabled` | Shows the DSH pointer: a dark soft triangle with a white outline and a blue glow. |
| Shrink DSH | On | `compactWindowEnabled` | Only in **Foreground** mode: the DSH main window shrinks to the top-right corner. |
| Progress overlay | On | `progressOverlayEnabled` | The semi-transparent progress window in a corner; **Adjust overlay** is at the top right of the card. |
| Task list | Plan | `taskListMode` | Plan (`plan`) or Auto (`auto`). |
| Esc to stop | Esc | `stopShortcut` | Click **Add key** to record an extra stop key or chord, such as F8 or Ctrl+Alt+K; **Remove** clears it. |

**More options** contains:

| Option | Default | Key |
|---|---|---|
| Banner text | "DeepSeek Harness is using your computer" | `indicatorText` |
| Banner position | Top | `indicatorPosition` |
| Keep visible after an action | 800 ms (200–3000) | `indicatorIdleMs` |
| Show the stop key on the banner | On | `indicatorStopHint` |
| Visible in remote sessions and recordings | On | `remoteIndicatorVisible` |
| Overlay content | Source (or "AI summary", which costs extra tokens) | `progressOverlayMode` |
| Overlay opacity (%) | 60 (20–100) | `progressOverlayOpacity` |
| Overlay position | Top right (any corner; becomes custom after dragging) | `progressOverlayPosition` |
| Lock overlay; clicks pass through | On | `progressOverlayLocked` |
| Overlay lock shortcut | Empty | `progressLockShortcut` |

While **Visible in remote sessions and recordings** is on, remote-control tools, screen sharing and recorders can capture the cues and the progress overlay, including the model's reasoning and replies shown in it. When off, the plugin asks Windows to exclude them on the capture paths that support it. Click **Preview** to see the cues on screen.

## Updates

| Option | Default | Key | Notes |
|---|---|---|---|
| Auto-check | On | `updateCheck` | Checks npm for the latest version when DSH starts. |
| Auto-update | Off | `autoUpdate` | Installs a new version found at startup; it takes effect after a restart. Not available under `dsh web`. |

See [Installation and Updates](Installation-and-Updates#updating).

## Advanced

| Option | Default | Key | Notes |
|---|---|---|---|
| Local icon detection (experimental) | Off | `visualControlsEnabled` | Turn on when DSH sees a window but can't find its toolbar icons. Uses a local OmniParser model, see below. |
| Trigger | Auto fallback | `visualFallbackMode` | Auto fallback (`auto`): detects icons when the control tree is sparse or truncated. Explicit only (`explicit`): only when asked, which saves GPU memory. |
| Python path | Empty | `visualPython` | When empty, finds the environment created by the setup guide. |
| Workflows | — | — | Copy example prompts; view, edit, disable or delete saved workflows. |
| Learning | If asked | `learningMode` | If asked (`explicit`), Auto (`auto`) or Off (`off`). |
| Review | Weekly | `learningFrequency` | Daily, Weekly or Every 20 tasks. Only changeable with Auto learning. |

Workflows and learning are covered in [Workflows and Learning](Workflows-and-Learning).

### Local icon detection

- **Environment**: Python 3.11. The first detection downloads about 281 MB of models; describing unfamiliar icons downloads about 1.08 GB more. A CUDA-capable environment uses an NVIDIA GPU automatically; otherwise the CPU is used. In Virtual machine mode, prepare this inside the guest.
- **Easiest way**: expand **Set up and check icon recognition**, copy **Recommended: let DSH do it** at the top, and send it to DSH so it prepares the Python environment and packages for you.
- **Do it yourself**: on the Windows that runs the desktop backend, run

  ```powershell
  python -m pip install torch==2.7.0 torchvision==0.22.0 --index-url https://download.pytorch.org/whl/cpu
  python -m pip install "transformers==4.46.3" "huggingface-hub>=0.26,<1" pillow numpy timm einops safetensors
  ```

  then click **Check environment**. It lists the Python version, missing packages and the model source, and points to the step to fix.
- **If Hugging Face cannot be reached**: use the two commands under **If Hugging Face cannot be reached** on the settings page to prepare the models through hf-mirror.com into `%LOCALAPPDATA%\dsh-vision\models` (about 1.4 GB). Every file is checked against a pinned SHA-256 before loading, so a mirror cannot swap the models. Setting `HF_ENDPOINT` to a mirror globally is not recommended.
- **Offline use**: in the plugin folder on a connected machine, run `python scripts/visual-controls.py --prepare <model folder>`, copy the whole folder to the target machine, and point the `WCU_VISION_MODELS` environment variable at it.

The result is reported in `vision.status` of the tool result: `ready` means done; with `loading`, wait a moment and observe the same window again; with `unavailable`, check `reason`.

## Related pages

[Work Modes and VMs](Work-Modes-and-VMs) · [Browser Use](Browser-Use) · [Tools Reference](Tools-Reference) · [Standalone MCP and Environment Variables](Standalone-MCP-and-Environment-Variables)
