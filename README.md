# Clip Island

Clip Island（剪贴岛）Windows 桌面客户端发布仓库：只存放安装包与自动更新清单 `latest.json`，源码不在此仓库。

## 下载安装

前往 [Releases](https://github.com/Eliauk2/clip-island-releases/releases/latest) 下载最新的 `Clip Island_x.y.z_x64-setup.exe`，运行安装即可（当前用户安装，无需管理员权限）。

- 升级时先退出正在运行的 Clip Island（托盘图标右键 → 退出），再直接运行新版安装包覆盖安装，**无需卸载**，数据会保留。
- 安装后的应用会在启动后和「设置 › 关于」中自动检查本仓库的 `latest.json`，确认后可在应用内下载、验签、覆盖安装并自动重启。
- 历史版本与各版本更新说明见 [Releases](https://github.com/Eliauk2/clip-island-releases/releases)。

## 自动更新说明

应用通过 `https://github.com/Eliauk2/clip-island-releases/releases/latest/download/latest.json` 获取最新版本，下载的安装包会使用内置公钥校验签名。Release 不要标记为 Pre-release，否则 `latest` 不会指向它。
