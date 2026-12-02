# 0.18.5 · Mac 新 Work 会话发现修复

Mac 0.18.5 修复扫描中条目移走导致整轮会话发现中断，以及大日志初次回放时会话标识和读取进度未保留的问题。仍须有兼容日志写入；不根据聊天内容推断状态，不估算 Token。Mac 平台构建配置继续使用已发布音乐版的应用标识，保留原设置目录和系统权限身份。Windows 0.18.5 从同一修复代码重新构建，包含会话发现修复及此前的退出卡死修复；云端离线安装后重跑七项原生退出检查。

本机 131 项 Rust、84 项前端测试通过；隔离 Mac 原生测试通过启动后新建日志自动接入、精确数字用量、匹配完成事件及重启不重复展示旧任务。GitHub 两端构建与界面回归通过。用户所遇间歇问题未稳定复现，本次针对可复现的发现竞态修复，不宣称覆盖所有客户端格式或所有环境。

[Mac DMG](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-mac-universal.dmg) · [Mac ZIP](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-mac-universal.zip)

[ChatGPT-Pulse-0.18.5-windows-x64-music-offline-setup.exe](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-windows-x64-music-offline-setup.exe)

[ChatGPT-Pulse-0.18.5-windows-x64-music-online-setup.exe](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/ChatGPT-Pulse-0.18.5-windows-x64-music-online-setup.exe)

[SHA256SUMS.txt](https://github.com/voidlph-dev/chatgpt-pulse/releases/download/v0.18.5/SHA256SUMS.txt)

最低 macOS 13.3，音乐采集仍需 14.2+；仍为临时签名、未公证。本轮没有重测真实音频或用户 Windows 原电脑；Windows 10、异机和干净系统仍待验证。根许可与角色素材不变，实机演示继续保留。
