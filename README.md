# LOL Companion

Windows 10 / 11 x64 对局协作助手发行页。

**[下载最新正式版](https://github.com/wztimbo/LOLCompanion/releases/latest)** · 在 Assets 中选择以 `-Setup.exe` 结尾的文件。免安装版请完整解压 ZIP。

1. 填写自己的 Qwen API Key，运行综合测试并确认 Windows 权限提示。
2. 检测通过后进入监控，未启用自动监控时点击“开始监控”。进入对局后按住 Tab 查看面板，松开隐藏。按住 Tab 时用鼠标左键拖动模块标题，位置自动保存。
3. 更新前停止观察并保存设置。点击“检查更新”并确认，软件会下载、校验、安装并重启。若 0.4.1 及更早版本无法连接旧地址，请手动覆盖安装一次。

安装版默认勾选 Windows 登录自启，可在 Windows 启动设置中关闭。模型测试使用合成图。观察期间，游戏截图、聊天和对局数据会发送到配置的模型服务，可能产生费用。当前版本不使用摄像头。用户数据保存在 `%LOCALAPPDATA%\LOLCompanion`。

本仓库仅发布软件和签名更新文件。应用使用 Ed25519 验证更新清单，Windows 安装程序尚未进行 Authenticode 签名。本项目非 Riot Games 官方产品。
