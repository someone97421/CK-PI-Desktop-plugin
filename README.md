# 这是一个助手 · 插件下载

**[下载最新版插件（`.piplug`）](https://github.com/someone97421/CK-PI-Desktop-plugin/releases/tag/plugins-latest)** · **[下载桌面应用](https://github.com/someone97421/CK-PI-Desktop/releases)** · [返回源码仓库](https://github.com/someone97421/CK-PI-Desktop)

本仓库负责插件介绍与下载；源码、开发说明和[插件打包指引](https://github.com/someone97421/CK-PI-Desktop#内置与可选插件)在主仓库。

1. 先安装兼容版本的「这是一个助手」。已有内置插件通常不用再导入；默认关闭的插件可以直接在设置里启用。
2. 下载需要的 `.piplug`，在应用的「设置 → 插件」中导入，然后按提示启用和授权。Computer Use 请选对应平台；Windows 版和 Mac 版不能同时安装。
3. 发布页列出各包的版本、平台和 SHA-256 校验值。

## 随应用内置

| 插件 | 用途 | 安装说明 |
| --- | --- | --- |
| 浏览器（`pi.browser`） | 在右侧工作面板打开网页，让助手操作该面板中的页面。 | 随应用内置，依赖桌面宿主。 |
| 文件管理器（`pi.file-manager`） | 浏览项目文件、预览和编辑、拖拽移动；可在面板查看 Git 差异、提交和同步。 | 随应用内置。 |
| 终端（`pi.terminal`） | 在右侧工作面板开多个终端标签，切换 Shell 配置，运行本地命令。 | 随应用内置。 |
| 子代理观测（`local.subagent-observer`） | 查看子代理进度与执行记录，并按需停止任务或撤销召回。 | 随应用内置；只观察真实的子代理任务。 |
| [局域网远控](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/lan-remote-control)（`local.lan-remote-control`） | 从局域网网页或 Chromium 扩展侧栏使用桌面端聊天，连接由桌面应用提供。 | 随应用内置；启用局域网远控前在应用内配置登录。浏览器扩展[单独下载](https://github.com/someone97421/ck-pi-desktop-browse/releases)。 |
| [Codex 宠物](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/codex-pet)（`local.codex-pet`） | 导入 Codex 格式宠物，使用桌面浮窗、快捷聊天和会话活动面板。 | 可选内置，默认关闭。 |
| [会话自动命名](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/session-title)（`net.aiuo.session-title`） | 用所选模型按提示词为新会话生成简洁标题。 | 可选内置，默认关闭。 |
| [追问建议](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/next-reply)（`ck.follow-up`） | 在一轮对话结束后提供不同方向的追问气泡，点击填入输入框。 | 可选内置，默认关闭。 |

## 独立可选插件

| 插件 | 用途 | 安装说明 |
| --- | --- | --- |
| [整会话文件审查](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/file-review)（`local.file-review`） | 按文件汇总整个会话的改动，补充应用原生的逐轮审查。 | 下载并手动导入。 |
| [Canvas Bridge](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/canvas-bridge)（`local.canvas-bridge`） | 把画布接到右侧面板，引用画布节点、截取视口并调用画布工具。 | 手动导入；需要可以连接的画布服务。 |
| [ZCode Pool](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/zcode-pool)（`local.zcode-pool`） | 通过官方客户端复用本机 ZCode 登录，连接 Start Plan 模型。 | 手动导入；需要 Node.js 22 或更高版本、ZCode 和有效登录。详见插件说明。 |
| [Computer Use · Windows](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/computer-use-win)（`cn.star.computer-use`） | 控制 Windows 桌面应用，附带 Office 操作技能、应用允许列表与急停。 | 下载带 `win-x64` 的包；已内置离线驱动，不用另装。 |
| [Computer Use · macOS](https://github.com/someone97421/CK-PI-Desktop/tree/main/plugins/computer-use-mac)（同一 ID） | 控制 macOS 桌面应用，支持 Apple Silicon 和 Intel。 | 下载带 `mac-universal` 的包，Apple Silicon 与 Intel 通用；已内置离线签名驱动。首次使用按插件面板引导开启辅助功能和屏幕录制权限，勿用 Windows 包替代。 |

Windows 和 Mac 的 Computer Use 各只保留一版，其余插件各保留一个最新版。新包上传并核对成功后才替换旧包，和主程序安装包发布互不影响。
