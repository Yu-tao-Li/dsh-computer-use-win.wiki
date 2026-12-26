**简体中文** | [English](Standalone-MCP-and-Environment-Variables)

除原生支持 **DeepSeek Harness**（DSH）外，Computer Use Win（`dsh-computer-use-win` `v0.7.3`）本身也是一个零第三方运行时依赖的标准本地 `stdio` MCP 服务，可接入 **多款 Windows AI 客户端**（例如 **Antigravity**、OpenClaw、Cursor、WorkBuddy、TRAE、Qoder，以及 OpenCode、Windsurf、Cline、VS Code、Gemini CLI、ZCode、Kimi Code、AutoClaw、LobsterAI、Hermes Agent、Goose、Kilo Code、GitHub Copilot 等任意本地 `stdio` MCP 客户端）。

本页说明单包分发与默认隔离边界、多客户端接入（`wcu-install`）、独立设置与按实例急停（`wcu-settings`）、与 DSH 使用的区别，以及全部环境变量。完整多端接入指南与可复制提示词也可查看仓库 [`docs/multi-harness.md`](https://github.com/Yu-tao-Li/dsh-computer-use-win/blob/main/docs/multi-harness.md)。

## 单包分发与默认隔离

环境要求：Windows 10/11 + Node.js 22 或更新版本。

- **唯一 npm 包 `dsh-computer-use-win@0.7.3`**：同时提供 DSH 插件以及三条 CLI 命令：`wcu-mcp`（本地 `stdio` MCP 服务，入口 `mcp/server.mjs`）、`wcu-settings`（独立设置与按实例恢复，入口 `mcp/settings-web.mjs`）和 `wcu-install`（多款 Windows AI 客户端接入与 Antigravity 插件模板）。
- **默认完全不运行**：多端适配脚本与模板随主包分发，但在安装插件、启动 DeepSeek Harness、启动 MCP、打开设置页或展开设置页底部的 **配置其他 AI 客户端** 卡片（`内置 22 款 · MCP 通用`）时**零加载、零探测本机软件、零网络请求、零外部写入**；仅当你显式执行 `wcu-install` 或 `wcu-settings web --harness <id>` 时才按需运行。

推荐使用一条命令全局安装，避免写入临时的 `_npx` 缓存路径；以后只需执行 `npm install -g dsh-computer-use-win@latest` 并重启各客户端即可原地升级，无需重新改配置：

```powershell
# 单包全局安装，同时获得 wcu-mcp、wcu-settings 与 wcu-install
npm install -g dsh-computer-use-win
```

如果你已使用 DeepSeek Harness Desktop，也可打开 **设置 → 电脑操控** 底部的 **配置其他 AI 客户端** 独立卡片（标注 `内置 22 款 · MCP 通用`，支持按 A–Z 搜索客户端 `#230`，零扫描、零联网、零外部写入），通过快捷选项（Antigravity、OpenClaw、Cursor、WorkBuddy、TRAE、Qoder）或 A–Z 搜索选择器查看全部 22 款内置客户端、复制单包安装与 `--dry-run` 预览命令，或一键复制发给 DSH 的配置提示词；任意其他 MCP 客户端也可直接通过 `wcu-mcp` 接入。

### 手动配置标准 `stdio` MCP

也可以直接在任何支持本地 `stdio` MCP 的客户端配置中调用全局安装的 `wcu-mcp`（或 `node.exe` + 全局 `dsh-computer-use-win/mcp/server.mjs`），并通过 `WCU_HARNESS_ID` 隔离数据目录与浮窗品牌：

```json
{
  "mcpServers": {
    "wincu": {
      "command": "wcu-mcp",
      "args": [],
      "env": {
        "WCU_HARNESS_ID": "antigravity",
        "WCU_TOOL_MODE": "full"
      }
    }
  }
}
```

> 若使用 `npx -y dsh-computer-use-win` 临时运行，每次缓存变动可能改变解析路径；长期多端使用仍建议全局安装。

## 多客户端接入（`wcu-install`，multiple Windows AI 客户端）

`wcu-install` 严格区分可无损自动合并的纯 JSON 配置与复杂格式配置，绝不做有损改写：

### 能力矩阵（Antigravity 优先）

| 接入模式 | 数量 | 支持的客户端 ID | 说明 |
|---|---:|---|---|
| **安全 JSON 合并（`safe_auto_write`）** | 7 | `cursor`、`vscode`、`gemini-cli`、`windsurf`、`cline`、`claude-code`（支持 `--use-cli`）、`claude-desktop` | 受 `#167` OS 内核独占锁、严格 UTF-8、无损数字、BOM/CRLF/缩进保留、同步目录外私有备份与清单哈希保护；遇注释、符号链接或非法数字自动退回 `snippet_only` |
| **精确片段模式（`snippet_only`）** | 15 | **`antigravity`**、`openclaw`、`workbuddy`（含 CodeBuddy）、`trae`（国际版/CN）、`qoder`、`opencode`（JSONC）、`zcode`、`kimi-code`、`autoclaw`、`lobsterai`、`hermes`（YAML）、`goose`（YAML）、`kilocode`（JSONC）、`copilot`（CLI）、`codex`（TOML，支持 `--use-cli`） | 针对 JSONC / TOML / YAML 或多形态产品输出精确可粘贴片段与路径说明，不覆盖原生文件 |
| **内置浮窗品牌识别 / 通用 `stdio`** | 2+ | `qwen-work`（千问办公）、`doubao-work`（豆包工作）及任意自定义 `stdio` 客户端 | 在客户端「自定义本地命令 / `stdio` MCP」中填写 `node.exe`、`.../dsh-computer-use-win/mcp/server.mjs` 与 `WCU_HARNESS_ID=<id>` |

> 仅支持远程 SSE URL 连接器的客户端（例如百度搭子 DuMate）无法拉起本地 `stdio` 子进程；出于安全原则，Computer Use Win 默认不暴露未鉴权的本机 HTTP/SSE 远控端点，暂不支持直连。

### 常用 `wcu-install` 命令

```powershell
# 列出 22 项精选目标并探测本机已安装客户端
wcu-install list
wcu-install detect

# 零写盘预览（展示脱敏路径与变更键）并生成片段或执行安全合并
wcu-install install antigravity --dry-run --json
wcu-install install cursor --dry-run --json
wcu-install install cursor

# Antigravity 原生插件（含 SHA-256 校验、外部浏览器优先规则与设置入口）与技能模板
wcu-install plugin antigravity --dry-run
wcu-install plugin antigravity --prefer-external-browser on
wcu-install skill antigravity

# 打开指定客户端的本地 Web 设置页
wcu-install settings antigravity

# 安全卸载（仅移除清单登记且未被手改的条目，自动备份）
wcu-install uninstall cursor --dry-run
wcu-install uninstall cursor

# 客户端配置检查与按需版本检查（分别报告 runtimeVersion 与 kitVersion）
wcu-install doctor
wcu-install check-update
```

## 独立设置、本机 Web 设置页与按实例急停（`wcu-settings`，`#179`）

在非 DSH 客户端中运行时，Computer Use Win 自动启用按客户端严格隔离的数据目录、动态品牌进度浮窗与按实例急停机制：

- **数据隔离与共享扩展根**：每个独立客户端通过 `WCU_HARNESS_ID=<id>`（未设置时默认 `wincu`）将独立设置、工作流和操作经验保存在 `%LOCALAPPDATA%\win-computer-use\harnesses\<id>`（或显式 `WCU_DATA_DIR`），与 DSH 的 `%USERPROFILE%\.dsh\dsh-computer-use-win` 完全隔离。Edge / Chrome / Firefox 142+ 扩展的每用户 Native Messaging 主机注册（Firefox 注册 `com.dsh.computer_use.firefox.json` 至 `HKCU\Software\Mozilla\NativeMessagingHosts`）与密钥目录保持跨客户端共享，配对不会互相覆盖。
- **动态品牌进度浮窗与按实例急停（`#179`）**：进度浮窗按当前客户端显示品牌（如 `Antigravity 正在使用你的电脑`），仅展示白名单动作文案与活跃调用数，绝不显示原始参数、窗口标题、网址或模型思考。点击浮窗上的 **停止本实例** 或按 `Pause` 键仅停止当前这一路 MCP 实例，不影响同机其他客户端（物理 `Esc` 仍作用于全局前台桌面操作）。
- **人工显式恢复（绝不静默恢复）**：独立实例被停止后，报错中会给出带 `--harness` 与 `--pid` 的精确恢复命令，由你本人在终端运行 `wcu-settings resume` 或重启该 MCP 服务后恢复。

### `wcu-settings` 全部子命令

```powershell
# 查看 / 修改 / 重置指定客户端的独立设置（清晰区分保存后生效项与需重启项）
wcu-settings get --harness antigravity
wcu-settings set progressOverlayOpacity 85 --harness antigravity
wcu-settings set toolPreset lite --harness antigravity
wcu-settings reset --harness antigravity

# 恢复已停止的独立实例（指定 PID，或显式 --all 恢复当前命名空间全部已停止实例）
wcu-settings resume --harness antigravity --pid <PID>
wcu-settings resume --harness antigravity --all

# 启动短时本机加固 Web 设置页（仅监听 127.0.0.1，含「环境检查」、所有者 ACL 门禁、损坏配置安全备份恢复 #228，保存后显示「本机设置已保存」，空闲自动退出）
wcu-settings web --harness antigravity

# 独立环境检查与按需检查更新
wcu-settings doctor --harness antigravity
wcu-settings check-update
```

### 4 类状态与检查入口的区别

| 入口 | 检查范围 | 说明 |
|---|---|---|
| DSH 设置页 **服务状态 → 展开详情**（按钮 **刷新**） | 实时 4 层运行与连接状态 | 查看 DSH 内的桌面服务、扩展本地连接、浏览器扩展连接与标签页状态 |
| DSH 对话 **`/wincu doctor`**（**连接诊断**，按钮 **重新检查**） | 实时 4 层连接诊断 | 不消耗模型 token，可输出 4 层检查结果并 **复制排障摘要** |
| 独立 Web 设置页 **环境检查**（按钮 **重新检查**） / **`wcu-settings doctor`** | 本地静态环境与权限 | 检查 Node.js 版本（`>=22`）、本机桌面组件文件、客户端设置与扩展连接文件（可选），**不同于实时浏览器连接检查**；CLI `wcu-settings doctor` 还会报告命名管道提权与权限匹配状态 |
| **`wcu-install doctor`** | 独立客户端接入配置 | 检查已配置独立 AI 客户端的 MCP 清单、路径与接入状态 |

### 独立模式自动连接浏览器扩展（`0.2.0` / `0.2.1`）

当本机当前用户已完成 **Computer Use Win 浏览器连接扩展** 的原生宿主登记（共享 `browser-host/secret` 存在且路径无符号链接/目录联接）时，独立运行的 `wcu-mcp` 会在启动时自动发现并连接每用户 Named Pipe Broker，无需重复手工配对（如需关闭自动连接，可设 `WCU_BROWSER_EXTENSION=0`）。

- **扩展版本与浏览器状态（`v0.7.3` / `0.2.1`，零新增浏览器权限）**：
  - **Firefox 142+ MV3 扩展 `0.2.1`**（`#186`、`#246`/`#247`、`#249`，Gecko ID `computer-use-win@computeruse.win`）：**已在 [Firefox 附加组件商店（Mozilla AMO）](https://addons.mozilla.org/firefox/addon/computer-use-win/) 上线**，亦支持 Mozilla 签名 [`.xpi`](https://addons.mozilla.org/firefox/downloads/file/5472261/computer_use_win-0.2.1.xpi) 离线持久安装（未签名 ZIP / `about:debugging` 仅限临时调试）；注册 `com.dsh.computer_use.firefox.json` 至 `HKCU\Software\Mozilla\NativeMessagingHosts`（`v0.7.3` 起自动识别非默认盘符目录的官方 Firefox），支持三档权限、30 分钟内存同源授权、布尔型跨会话 `leasedElsewhere` 占用提示、3 页签侧栏（**实时任务 / 资料库 / 权限与诊断**，不含示范录制）、隐私幕布、A/B 类门禁与多客户端会话隔离，声明 `browsingActivity`、`websiteContent` 与可选 `bookmarksInfo`（无可选 `notifications`），与实验性无头 Firefox WebDriver BiDi 相互独立。
  - **Microsoft Edge 加载项商店与 Chrome 应用商店**：**`0.2.1`** 随商店审核分批自动更新（过审后带 `leasedElsewhere` 与 `#189` 操作记录），线上 **`0.2.0` 继续可用并兼容 `v0.7.3`**（亦适用于 Brave `#197`/`#198`；Chromium 离线 ZIP 位于 `v0.7.3/dsh-computer-use-win-extension-0.2.1.zip`，`v0.7.3` 随包开发者模式 `browser-extension\` 目录内置 `0.2.1`；`v0.7.3` Broker 对 `0.2.0` 亦双向兼容跨会话占用标记）。
- **提权命名管道修复（`v0.7.1`，`#187`、`#188`）与 ACL 门禁（`v0.7.2`，`#222`、`#228`）**：当独立客户端或主服务以管理员权限运行、而浏览器在普通权限下启动扩展宿主时，`v0.7.1` 仅为提权主监听管道按当前用户 SID 追加最小客户端读写 ACE `0x0012019B`（不含创建管道实例、删除、`WRITE_DAC`、`WRITE_OWNER`，绝不向 `Everyone`/`Anonymous` 开放写权限）；`wcu-settings doctor` 第 2 层保留布尔型提权状态，并在 `PIPE_ACCESS_DENIED` 时给出脱敏排查指引且不修改 NTFS ACL。`v0.7.2` 为独立 `wcu-settings web` 新增所有者 ACL 门禁与损坏配置安全备份恢复（`#228`）。
- 旧版 `0.1.2` 仍兼容单客户端基础操控，但在多个客户端/会话通过 Named Pipe Broker 共享复用时会返回 `EXTENSION_UPGRADE_REQUIRED`，调用 `browser_borrow` / `browser_return` 会返回 `BROWSER_EXTENSION_UPGRADE_REQUIRED`；直接从商店升级到 **`0.2.0+`**（推荐 **`0.2.1`**）后即可完整支持多客户端并发共享与任务级标签页借还。

## 和在 DSH 里用的区别

| | 在 DSH 里 | 独立运行（非 DSH 客户端） |
|---|---|---|
| 设置方式 | DSH 设置页（含顶部 **服务状态** 栏与展开详情、**工作方式与工具** 等分区） | `wcu-settings`（CLI 与本地 `127.0.0.1` Web 设置页，含 **环境检查**，保存后提示 **本机设置已保存**）+ 环境变量 |
| 数据目录 | `%USERPROFILE%\.dsh\dsh-computer-use-win`（可用 `DSH_HOME` 改根） | `%LOCALAPPDATA%\win-computer-use\harnesses\<WCU_HARNESS_ID>`（默认 `wincu`）或显式 `WCU_DATA_DIR` |
| 默认工具 | 全部 26 项（可在设置页切换） | 全部 26 项（用 `wcu-settings`、`WCU_TOOL_MODE` 或 `WCU_ENABLED_TOOLS` 调整） |
| 敏感操作（读本机文件、上传、带参数启动程序等） | 由 DSH 弹出批准 | **默认拒绝**，需要用环境变量明确放行 |
| 截图返回 | 以本地 PNG 路径返回（`WCU_IMAGE_MODE=file`） | 默认返回内联 MCP 图片块（可设 `WCU_IMAGE_MODE=file`） |
| 进度浮窗 | 按 DSH 一轮对话显示 | 按单次调用显示，自动带客户端品牌（如 `Antigravity 正在使用你的电脑`） |
| 停止与恢复 | 下一轮对话自动恢复 | 按实例停止（**停止本实例** / `Pause`）仅停当前进程，需显式 `wcu-settings resume --harness <id> --pid <PID>`（或 `--all`）或重启；物理 `Esc` 保持全局 |
| 浏览器扩展 | 自动登记并接入共享每用户 Named Pipe Broker（Edge / Chrome / Firefox 142+） | 自动复用已登记的共享每用户 Named Pipe Broker（Edge / Chrome / Firefox 142+；多端共享需扩展 `0.2.0`，Chrome `0.1.2` 报 `EXTENSION_UPGRADE_REQUIRED`） |
| 工具列表变化 | DSH 桥接自动刷新 | 客户端需处理 `notifications/tools/list_changed`，否则需手动刷新或重连 |

## 环境变量

> **注意**：在 DSH 里，大部分运行参数由设置页自动生成，请用设置页修改，不要手动设置。

### 客户端身份、数据隔离与界面

| 变量 | 说明 |
|---|---|
| `WCU_HARNESS_ID` | 小写客户端命名空间，须匹配 `^[a-z][a-z0-9-]{0,31}$`（如 `antigravity`、`cursor`、`qwen-work`、`doubao-work`；默认 `wincu`）。隔离 `%LOCALAPPDATA%\win-computer-use\harnesses\<id>` 数据并决定浮窗品牌；非法值直接报错 `INVALID_HARNESS_ID` |
| `WCU_DATA_DIR` | 显式指定绝对本地私有 NTFS 数据根目录，优先级高于 `WCU_HARNESS_ID` 与 `DSH_HOME`。严格校验：禁止 UNC/设备路径、ADS、符号链接/目录联接与盘符根目录（违者报 `INVALID_WCU_DATA_DIR` / `WCU_DATA_ROOT_ACL_FAILED`） |
| `WCU_HARNESS_NAME`、`WCU_HARNESS_SHORT_NAME` | 可选自定义浮窗完整名（最多 32 字符）与简称（最多 16 字符），仅影响展示，不改变存储或策略（自动过滤冒充系统安全提示与保留的 DSH 名称） |
| `WCU_LOCALE` | 覆盖界面与策略文案语言（如 `zh-CN`、`en-US`） |
| `WCU_WORK_MODE` | 覆盖 **桌面模式**：`quiet`（少打扰）、`fast`（前台操作）或 `direct` |
| `WCU_PROGRESS_OVERLAY=0` | 关闭独立模式原生 **进度浮窗** |

### 工具与图像

| 变量 | 说明 |
|---|---|
| `WCU_TOOL_MODE` | `full`（默认，**全部** 26 项）、`lite`（**常用**：11 个常用工具加管理工具）或 `lazy`（**按需加载**：只启动管理工具，其余按需加载） |
| `WCU_ENABLED_TOOLS` | 工具名的 JSON 数组，例如 `["screenshot","wait"]`。优先于 `WCU_TOOL_MODE`；允许空数组；名称无效会报错。与 `lazy` 同用时必须包含 `tools` |
| `WCU_IMAGE_MODE` | 设为 `file` 时，截图只返回本地 PNG 路径，不返回图片内容（DSH 默认如此设置） |
| `WCU_PARALLEL_MAX_INLINE_IMAGES` | 只读 `batch`（`parallel: true`）允许返回的最大内联图片数，默认 `6` |
| `WCU_PARALLEL_MAX_INLINE_IMAGE_BYTES` | 只读 `batch`（`parallel: true`）允许返回的内联图片解码总字节上限，默认 `4194304`（4 MiB） |

### 安全放行与防护

独立运行时，下面这些敏感操作默认被拒绝。多个值用竖线 `|` 分隔。

| 变量 | 说明 |
|---|---|
| `WCU_ALLOWED_FILE_ROOTS` | 允许网页读取的本机目录 |
| `WCU_ALLOWED_UPLOAD_ROOTS` | 允许上传的本机目录 |
| `WCU_ALLOWED_LAUNCH_PROGRAMS` | 允许带参数启动的程序（精确路径） |
| `WCU_ALLOW_LAUNCH_ARGUMENTS=1` | 广泛允许带参数启动程序；命令行解释器和脚本宿主仍然拒绝 |
| `WCU_STRICT_IM_SEND_GUARD=1` | 启用更严格的即时通讯软件发送防护 |
| `WCU_STANDALONE_TAINT_IDLE_MS` | 独立模式下 CaMeL 污点账本的空闲重置时长，范围 50–3,600,000 毫秒，默认 `90000`（90 秒） |

目录检查会解析 NTFS 目录联接。云服务器元数据地址、DSH 网页服务的本机端口和网络路径即使放行也会拒绝。

### 急停

| 变量 | 说明 |
|---|---|
| `WCU_FAILSAFE=0` | 关闭屏幕角落急停 |
| `WCU_FAILSAFE_CORNER` | 急停点的坐标，格式 `x,y`（默认是屏幕左上角） |
| `WCU_FAILSAFE_RADIUS` | 角落判定范围，1–100 像素，默认 `12` |
| `WCU_FAILSAFE_HOLD_MS` | 需要停留的时间，0–10000 毫秒，默认 `500` |

当前生效的配置见 `health` 结果里的 `failsafeDetails`。

### 浏览器

| 变量 | 说明 |
|---|---|
| `WCU_BROWSER_LANE=off` | 关闭浏览器通道 |
| `WCU_BROWSER_APP` | `default`、`edge`、`chrome`、`firefox`（实验）或 `custom` |
| `WCU_BROWSER_EXE` | 专用浏览器的程序路径，优先于 `WCU_BROWSER_APP`。Firefox 系程序走 Firefox 通道，其他按 Chromium 启动 |
| `WCU_BROWSER_HEADLESS=1` | 专用浏览器无头运行。默认开启 **显示专用浏览器窗口** |
| `WCU_BROWSER_SIGNIN=1` | 专用浏览器保留网站登录（每种浏览器一份配置）。默认关闭 |
| `WCU_BROWSER_PROFILE` | 专用浏览器配置的存放位置 |
| `WCU_BROWSER_DOWNLOADS` | 专用浏览器的下载位置 |
| `WCU_BROWSER_CDP_URL` | 额外连接这个 Chrome DevTools 端点 |
| `WCU_BROWSER_BIDI_URL` | 连接单独启动的 Firefox 的 WebDriver BiDi 端点，必须是本机回环地址，例如 `ws://127.0.0.1:9222/session` |
| `WCU_BROWSER_ATTACH_USER=1` | 允许通过远程调试连接你自己的 Chrome 或 Edge（每次连接仍需在浏览器里允许） |
| `WCU_BROWSER_EXTENSION=0` | 关闭独立模式对共享每用户浏览器扩展 Named Pipe 的自动连接 |
| `WCU_BROWSER_EXTENSION_SETUP` | `0` 或 `1`：强制关闭或开启浏览器扩展连接程序的自动登记 |

用 `WCU_BROWSER_BIDI_URL` 连接 Firefox 时，请用专门的自动化配置启动浏览器，不要指向你日常使用的配置。

### 本机识别图标

| 变量 | 说明 |
|---|---|
| `WCU_VISION_PYTHON` | 运行图标识别的 Python 程序路径 |
| `WCU_VISION_MODELS` | 预先准备好的模型目录（离线使用） |
| `WCU_VISION_DEVICE` | `cpu` 或 `cuda` |
| `WCU_VISION_FALLBACK_MODE` | `auto`（控件稀疏时自动识别）或 `explicit`（只在明确要求时识别） |

独立运行时同时设置 `WCU_VISION_PYTHON` 和 `WCU_VISION_MODELS`，才能使用图标识别。

### 数据与操作经验

| 变量 | 说明 |
|---|---|
| `DSH_HOME` | DSH 数据根目录。DSH 宿主下插件数据在 `dsh-computer-use-win` 子目录，默认 `%USERPROFILE%\.dsh\dsh-computer-use-win`；每用户浏览器扩展共享根也沿用此位置 |
| `WCU_TEST_CASE_DIR` | 工作流的存放目录 |
| `WCU_EXPERIENCE_DIR` | **操作经验** 的存放目录 |
| `WCU_LEARNING_MODE` | `off`（关闭）、`explicit`（说了才学）或 `auto`（自动记录），对应设置页的 **操作经验** 模式 |

## 相关页面

[工具参考](工具参考) · [错误码速查](错误码速查) · [安全与隐私](安全与隐私) · [开发指南](开发指南)
