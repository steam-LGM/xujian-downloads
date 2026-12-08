# 序间 · Windows 客户端

序间把日历、任务、知识库、联系人和常用文档放在一处。本机办公可离线使用，首次打开无需注册。适合想先在自己电脑上整理工作资料的人试用。

**[下载序间 0.1.0 · Windows x64 安装包](https://github.com/steam-LGM/xujian-downloads/releases/download/v0.1.0-preview.20261203/LocalOffice-0.1.0-Setup.exe)**  
2026 年 12 月 3 日构建，约 641 MiB。[发行记录与校验文件](https://github.com/steam-LGM/xujian-downloads/releases/tag/v0.1.0-preview.20261203) · [完整使用说明](https://github.com/steam-LGM/xujian-downloads/blob/main/user-guide.md) · [备份与恢复](https://github.com/steam-LGM/xujian-downloads/blob/main/backup-format.md)

## 安装与首次使用

1. 在 Windows 64 位（x64）电脑上下载安装包。安装器要求 Windows 10 或以上及 .NET Framework 4.8。本版已在 Windows 11 x64 上测试。
2. 双击 `LocalOffice-0.1.0-Setup.exe`，选择安装位置。完成时可勾选开始菜单和桌面快捷方式。安装包内含 Office 编辑引擎，普通用户无需安装开发工具或 Microsoft Office。
3. 打开“序间”。可以先在“日历”建一个日程，或在“知识库”新建一个库，点击“导入文件”放入一份测试文档。导入会复制文件，电脑里的原件仍保留。

本次提供未签名的公开试用包。Windows 可能显示“未知发布者”；单位电脑如有安装限制，请联系设备管理员。要核对下载文件，在下载目录的 PowerShell 中运行：

```powershell
Get-FileHash -Algorithm SHA256 .\LocalOffice-0.1.0-Setup.exe
```

结果应与 `e29975aa0216c262bfaa0e1ac85b0064b16ae54dcd85d5916e825da1e4c05891` 相同。

## 资料、升级与卸载

- **备份与升级**　从右上角账户打开“设置 → 本地数据 → 创建完整备份”，把 `.officebackup` 文件存到资料库之外。已有旧版时，关闭序间及编辑窗口，再运行安装包覆盖安装。
- **转出知识库**　打开知识库，点击“导出知识库”可保存包含目录和文件的 ZIP。需要在另一台电脑恢复整套资料时，请使用完整备份。
- **卸载**　若打算重装，请在“是否删除本地文件？”中选“保留”。选“是”会清理序间管理的本地资料、设置和账号缓存，含已登记的自定义资料位置。单独保存的备份和外部原文件会保留。

## 联网功能与反馈

视频会议使用第三方会议服务，需要联网。共享屏幕时，参会人可看到主屏幕并听到系统声音。短信、QQ、微信登录、服务器备份和自动会议纪要依赖另外配置的账号或服务，本次公开试用未提供这些托管服务。

此包已通过 67 项本机专项检查，包括 Word、Excel、PowerPoint 文档编辑后重开、覆盖安装及备份恢复。完整回归、实际断网及系统重启复验、独立干净 Windows 电脑验收仍待完成。

遇到问题时，请写明 Windows 版本、安装包名称、操作步骤以及实际看到的提示。反馈区公开可见，请去掉截图中的私人文档、姓名和账号信息。[提交试用反馈](https://github.com/steam-LGM/xujian-downloads/issues)
