# Tasio

Tasio 是一款支持中文和英文的个人任务管理应用。你可以给任务添加标签、备注和图片，设置截止日期或按天、按周重复。离线时的更改会在恢复联网后同步。

## 下载 1.1.1-beta.2

| 平台 | 下载 | 安装 |
| --- | --- | --- |
| macOS 12 及以上，Intel / Apple Silicon | [通用版 ZIP](https://github.com/zhaomc911/Tasio-Releases/releases/download/v1.1.1-beta.2/Tasio-1.1.1-beta.2-macos-universal.zip) | 解压后将 Tasio 拖入「应用程序」 |
| Windows 10 / 11，x64 | [安装程序 EXE](https://github.com/zhaomc911/Tasio-Releases/releases/download/v1.1.1-beta.2/Tasio-1.1.1-beta.2-windows-x64-setup.exe) | 运行安装程序，从开始菜单打开 |

[版本说明和 SHA256 校验文件](https://github.com/zhaomc911/Tasio-Releases/releases/tag/v1.1.1-beta.2) · [历史版本](https://github.com/zhaomc911/Tasio-Releases/releases)

本测试版的 macOS 应用未经 Apple 公证，Windows 安装程序未使用 Authenticode 签名。首次安装时系统可能提示确认来源，部分受管理设备可能限制安装。

## 使用提示

- **标签**　长按标签进入编辑模式，拖动调整顺序。删除标签后，已完成任务仍会显示原标签，未完成任务会移除该标签。排序按账号保存在当前设备。
- **简易模式**　在「账户与设置」中切换到小面板，滚动查看未完成任务，直接添加或勾选任务。
- **桌面小组件**　macOS 14 及以上可在桌面右键选择「编辑小组件」，搜索 Tasio。Windows 用户可在 Tasio 设置中启用桌面小组件并选择尺寸。

## 应用内更新

在「账户与设置」中选择「检查更新」。下载完成后，应用会验证更新包的 Ed25519 签名。安装前请保存正在编辑的任务。

[macOS 更新清单](https://raw.githubusercontent.com/zhaomc911/Tasio-Releases/main/appcast.xml) · [Windows 更新清单](https://raw.githubusercontent.com/zhaomc911/Tasio-Releases/main/appcast-windows.xml)

## 反馈

请在 [Issues](https://github.com/zhaomc911/Tasio-Releases/issues) 中注明系统版本、Tasio 版本及复现步骤。请勿上传密码、登录令牌或私人任务内容。
