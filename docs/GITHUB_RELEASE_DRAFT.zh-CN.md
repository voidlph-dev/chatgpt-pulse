# ChatGPT Pulse 0.18.5 · 发布说明

仅提供 [最新版下载](https://github.com/voidlph-dev/chatgpt-pulse/releases/latest)，旧版安装包已撤下。

## 下载

**Mac 0.18.5 · 新 Work 会话识别修复 / Windows 0.18.5**。两端均从同一修复代码重新构建。

| 平台 | 下载 |
|---|---|
| Mac · Apple Silicon / Intel | [DMG 安装盘](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-mac-universal.dmg) · [ZIP 备份](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-mac-universal.zip) |
| Windows x64 | [完整离线版（推荐）](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-windows-x64-music-offline-setup.exe) · [小体积联网版](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-windows-x64-music-online-setup.exe) |
| 源码与校验 | [0.18.5 源码](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-source.zip) · [SHA-256 清单](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/SHA256SUMS.txt) |

## 本次修复

修复 Work 日志扫描期间子目录被移走时中断整轮发现的问题；自动跟随保留大日志初次回放的会话标识及读取进度，已有活跃任务仍优先。Mac 构建继续沿用已发布音乐版的应用标识，保留原设置目录。仍依赖兼容日志写入，不读取正文推测状态，不估算 Token，不增加模型请求。

Windows 0.18.5 包含本轮共用会话读取修复及此前的退出卡死修复。两种安装器任选其一，完整离线版含 WebView2 组件。

## 实机演示
Mac 应用真实采集，使用隔离模拟日志或生成的测试音源。画面不包含真实聊天；Token 数字不是模型测速。音乐 GIF 由真实 Core Audio 采集驱动，未录制桌面或系统音频文件。

| 麻衣 · 半环频谱 | 洛琪希 · 横条频谱 |
|---|---|
| <img src="https://raw.githubusercontent.com/voidlph-dev/chatgpt-pulse/main/docs/media/music-mai-arc-macos.gif" width="420" alt="Mac 麻衣半环频谱实录"> | <img src="https://raw.githubusercontent.com/voidlph-dev/chatgpt-pulse/main/docs/media/music-roxy-bars-macos.gif" width="420" alt="Mac 洛琪希横条频谱实录"> |

头像互动示例（早期 Mac 实录，模拟日志）：

<img src="https://raw.githubusercontent.com/voidlph-dev/chatgpt-pulse/main/docs/media/avatar-interaction-macos.gif" width="560" alt="Mac 原生头像互动演示，模拟日志">

[查看完整实机演示图集](https://github.com/voidlph-dev/chatgpt-pulse/blob/main/docs/DEMOS.md)

## 验证与边界

本机 131 项 Rust、84 项前端测试通过。Mac 打包程序在隔离数据目录完成启动后新建日志自动识别、精确数字用量、匹配完成和重启不重复展示旧任务的原生回归。GitHub 两端构建、界面回归通过。用户报告的间歇现象未稳定复现，本次修复覆盖可复现的扫描竞态和回放进度问题；不能承诺所有 Work 日志格式均可读取。

本轮没有重新验证真实系统音频、Intel/其他 Mac 或外接音频设备；历史音频实测不能代替本轮结果。Windows 0.18.5 本轮云端验收：云端七项退出场景和离线安装后退出测试通过；联网安装器未单独安装复测，真实音乐、硬件切换、Windows 10、问题原电脑和干净系统仍待验证。

[本轮 Mac 验证](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/MAC_VALIDATION.json) · [Windows 本轮验收](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/WINDOWS_EXIT_FIX_VALIDATION.json) · [两端构建来源](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/BUILD_PROVENANCE.json)

## 安装

退出旧版后安装；Mac 将应用拖到 Applications 覆盖同身份音乐版，保留设置、头像和历史。从 0.16.6 桌面身份升级可能需要重新配置，旧数据仍保留。Windows 安装器重新构建，沿用原安装步骤。

Mac 最低 13.3，音乐采集需 14.2+；Windows 音乐需 10 1703+。Mac 为临时签名、未公证；Windows 未签名，安装与浏览器信誉提示仍可能出现。非商用许可和角色素材边界保持不变。
