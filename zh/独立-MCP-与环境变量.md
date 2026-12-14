**简体中文** | [English](Standalone-MCP-and-Environment-Variables)

插件本身是一个标准的 MCP stdio 服务，除了 DSH，也可以接入其他支持 MCP 的客户端。本页说明独立运行的方法、和在 DSH 里用的区别，以及可用的环境变量。

## 独立运行

需要 Windows 和 Node.js 22 或更新版本。在 MCP 客户端的配置里加入：

```json
{
  "mcpServers": {
    "wincu": {
      "command": "npx",
      "args": ["-y", "dsh-computer-use-win"]
    }
  }
}
```

全局安装后也可以直接运行命令 `wcu-mcp`。插件没有第三方运行时依赖。

要传环境变量时，在同一个条目里加 `env`，例如只加载精简工具：

```json
{
  "mcpServers": {
    "wincu": {
      "command": "npx",
      "args": ["-y", "dsh-computer-use-win"],
      "env": { "WCU_TOOL_MODE": "lite" }
    }
  }
}
```

## 和在 DSH 里用的区别

| | 在 DSH 里 | 独立运行 |
|---|---|---|
| 设置 | 设置页 | 环境变量 |
| 默认工具 | 全部（可在设置页切换） | 全部（用 `WCU_TOOL_MODE` 或 `WCU_ENABLED_TOOLS` 调整） |
| 敏感操作（读本机文件、上传、带参数启动程序等） | 由 DSH 弹出批准 | **默认拒绝**，需要用环境变量明确放行 |
| 截图 | 以本地 PNG 路径返回 | 默认返回图片内容 |
| 接管提示 | 按 DSH 的一轮对话持续显示 | 没有轮次边界，按单次调用显示 |
| 停止后 | 下一轮自动恢复 | 下一次调用报告已停止，至少 30 秒内拒绝输入 |
| 工具列表变化 | DSH 桥接自动刷新 | 客户端需要处理 `notifications/tools/list_changed`，否则要手动刷新或重连 |

## 环境变量

> **注意**：在 DSH 里，这些值由设置页生成，请用设置页修改，不要手动设置。

### 工具

| 变量 | 说明 |
|---|---|
| `WCU_TOOL_MODE` | `full`（默认）、`lite`（11 个常用工具加管理工具）或 `lazy`（只启动管理工具，按需加载） |
| `WCU_ENABLED_TOOLS` | 工具名的 JSON 数组，例如 `["screenshot","wait"]`。优先于 `WCU_TOOL_MODE`；允许空数组；名称无效会报错。与 `lazy` 同用时必须包含 `tools` |
| `WCU_IMAGE_MODE` | 设为 `file` 时，截图只返回本地 PNG 路径，不返回图片内容（DSH 就是这样设置的） |

### 安全放行

独立运行时，下面这些操作默认被拒绝。多个值用竖线 `|` 分隔。

| 变量 | 说明 |
|---|---|
| `WCU_ALLOWED_FILE_ROOTS` | 允许网页读取的本机目录 |
| `WCU_ALLOWED_UPLOAD_ROOTS` | 允许上传的本机目录 |
| `WCU_ALLOWED_LAUNCH_PROGRAMS` | 允许带参数启动的程序（精确路径） |
| `WCU_ALLOW_LAUNCH_ARGUMENTS=1` | 广泛允许带参数启动程序；命令行解释器和脚本宿主仍然拒绝 |

目录检查会解析 NTFS 目录联接。云服务器元数据地址、DSH 网页服务的本机端口和网络路径即使放行也会拒绝。

### 急停

| 变量 | 说明 |
|---|---|
| `WCU_FAILSAFE=0` | 关闭屏幕角落急停 |
| `WCU_FAILSAFE_CORNER` | 急停点的坐标，格式 `x,y`（默认是屏幕左上角） |
| `WCU_FAILSAFE_RADIUS` | 角落判定范围，1–100 像素，默认 12 |
| `WCU_FAILSAFE_HOLD_MS` | 需要停留的时间，0–10000 毫秒，默认 500 |

当前生效的配置见 `health` 结果里的 `failsafeDetails`。

### 浏览器

| 变量 | 说明 |
|---|---|
| `WCU_BROWSER_LANE=off` | 关闭浏览器通道 |
| `WCU_BROWSER_APP` | `default`、`edge`、`chrome`、`firefox`（实验）或 `custom` |
| `WCU_BROWSER_EXE` | 专用浏览器的程序路径，优先于 `WCU_BROWSER_APP`。Firefox 系程序走 Firefox 通道，其他按 Chromium 启动 |
| `WCU_BROWSER_HEADLESS=1` | 专用浏览器无头运行。默认显示窗口 |
| `WCU_BROWSER_SIGNIN=1` | 专用浏览器保留网站登录（每种浏览器一份配置）。默认关闭 |
| `WCU_BROWSER_PROFILE` | 专用浏览器配置的存放位置 |
| `WCU_BROWSER_DOWNLOADS` | 专用浏览器的下载位置 |
| `WCU_BROWSER_CDP_URL` | 额外连接这个 Chrome DevTools 端点 |
| `WCU_BROWSER_BIDI_URL` | 连接单独启动的 Firefox 的 WebDriver BiDi 端点，必须是本机回环地址，例如 `ws://127.0.0.1:9222/session` |
| `WCU_BROWSER_ATTACH_USER=1` | 允许通过远程调试连接你自己的 Chrome 或 Edge（每次连接仍需在浏览器里允许） |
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

### 数据与学习

| 变量 | 说明 |
|---|---|
| `DSH_HOME` | DSH 数据根目录。插件数据在它下面的 `dsh-computer-use-win` 子目录，默认 `%USERPROFILE%\.dsh\dsh-computer-use-win` |
| `WCU_TEST_CASE_DIR` | 固定工作流的存放目录 |
| `WCU_EXPERIENCE_DIR` | 学习经验的存放目录 |
| `WCU_LEARNING_MODE` | `off`、`explicit` 或 `auto`，对应设置页的自我学习方式 |

## 相关页面

[工具参考](工具参考) · [安全与隐私](安全与隐私) · [开发指南](开发指南)
