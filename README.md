# 帧脉 · FramePulse 更新仓库

Android 游戏帧率监视、对局分析与 CPU / GPU 调度工具。此仓库提供签名安装包、版本清单和校验值。[查看源码](https://github.com/sxylik/FramePulse) · [提交问题](https://github.com/sxylik/FramePulse/issues)

## [下载最新版 APK](https://github.com/sxylik/FramePulse-Updates/releases/latest/download/FramePulse.apk)

**v0.6.3**　Android 8.0+ · Root · 1.40 MiB · 版本码 9

新增「设备适配」，改进旧内核调频识别、还原校验、Android 16 帧率采集与悬浮窗适配。本版已通过单元测试，尚未真机复测。[完整更新日志](https://github.com/sxylik/FramePulse-Updates/releases/tag/v0.6.3) · [历史版本](https://github.com/sxylik/FramePulse/releases)

### 覆盖安装

1. 结束录制，先还原正在运行的调度。若旧版本卡在等待还原，请保留应用数据及缓存。
2. 下载 APK，在电脑上使用 PowerShell 命令 `Get-FileHash .\FramePulse.apk -Algorithm SHA256`，与[本版校验值](SHA256SUMS.txt)比对。
3. 在手机上覆盖安装。建议保留系统温控。安装后可在设置中查看「设备适配」。遇到签名冲突时先核对来源，不要直接卸载。

### 固定更新地址

| 用途 | 地址 |
| --- | --- |
| 最新稳定版 APK | [FramePulse.apk](https://github.com/sxylik/FramePulse-Updates/releases/latest/download/FramePulse.apk) |
| 机器可读清单 | [latest.json](https://raw.githubusercontent.com/sxylik/FramePulse-Updates/main/latest.json) |
| APK 校验值 | [SHA256SUMS.txt](https://github.com/sxylik/FramePulse-Updates/releases/latest/download/SHA256SUMS.txt) |
| 版本说明 | [Releases](https://github.com/sxylik/FramePulse-Updates/releases) |

v0.6.3 使用手动更新。外部工具可读取清单，比对包名 `com.hypercore.booster` 和整数 `versionCode`，再使用清单中指定版本的 `downloadUrl`。请核对 APK 的 `sha256` 和原应用签名证书。主仓库的版本号文件与本仓库的固定文件名对应同一份 APK。
