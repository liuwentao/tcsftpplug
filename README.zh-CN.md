# Total Commander SFTP 插件

[English](README.md) · 简体中文

本项目基于 Christian Ghisler 的 Total Commander SFTP 插件 3.20 beta 1 源码（`sftpplug_src_320b1.zip`），增加了对 Windows 自带 OpenSSH Authentication Agent 的支持。原有 Pageant 认证仍可使用。[上游源码发布帖](https://www.ghisler.ch/board/viewtopic.php?p=490424#p490424)

## 下载与安装

从 GitHub 仓库的 **Releases** 下载 `sftpplug-windows.zip`，或者在 **Actions → Build Windows plugin** 的一次成功运行中下载 **sftpplug-windows**。在 Total Commander 中打开下载的 ZIP 即可启动安装。ZIP 包含 `sftpplug.wfx` 和 `sftpplug.wfx64`，Total Commander 会按自身位数加载插件。[Total Commander 插件安装说明](https://www.ghisler.ch/wiki/index.php?title=Plugins#Plugin_installation)

插件在运行时加载 `libssh2.dll`。构建包只包含插件及安装文件。首次安装时可从原版 SFTP 插件包复制同位数的运行库。32 位库放在插件目录，64 位库可放在同目录下的 `64` 子目录。Windows OpenSSH 认证使用 libssh2 导出的 `libssh2_userauth_publickey` 接口。[原版插件下载](https://www.ghisler.com/plugins.htm) · [libssh2 版本记录](https://libssh2.org/changes.html)

## 使用 Windows OpenSSH agent

1. 确认 Windows 已安装 OpenSSH 客户端。在管理员 PowerShell 中启用并启动服务。

   ```powershell
   Set-Service -Name ssh-agent -StartupType Manual
   Start-Service -Name ssh-agent
   ```

2. 用运行 Total Commander 的同一个 Windows 账户加载已获服务器授权的密钥，并确认它出现在 agent 中。以下命令使用 Windows 自带的 `ssh-add.exe`，私钥路径按实际情况修改。

   ```powershell
   & "$env:WINDIR\System32\OpenSSH\ssh-add.exe" "$env:USERPROFILE\.ssh\id_ed25519"
   & "$env:WINDIR\System32\OpenSSH\ssh-add.exe" -l
   ```

3. 在 Total Commander 的 SFTP 连接属性中选择 **Windows OpenSSH**。插件直接使用 `\\.\pipe\openssh-ssh-agent`，两个 agent 可以同时运行。[Microsoft OpenSSH 密钥管理](https://learn.microsoft.com/windows-server/administration/openssh/openssh_keymanagement)

在连接属性中选择 **Automatic (OpenSSH first)** 时，插件优先使用 Windows OpenSSH。OpenSSH agent 不可用或没有密钥时，插件会尝试 PuTTY Pageant。此前保存为自动识别的连接也使用此顺序。要固定使用某个后端，可直接选择 **Windows OpenSSH** 或 **PuTTY Pageant**。使用密码或密钥文件时，选择 **No SSH agent**。

## 设置默认远程目录

在 Total Commander 的 SFTP 连接属性中，将 **Default remote directory** 填为远程绝对路径，例如 `/home/lwt`。保存后，断开已打开的连接，再从 SFTP 连接列表打开，即可进入指定目录。

如果连接地址也带有路径，插件优先使用此字段。留空时沿用地址中的路径，地址中也没有路径时打开远程根目录。快速连接可设置本次打开的目录。

## 本地构建

安装 Visual Studio 2022 的 **使用 C++ 的桌面开发** 工作负载、MSVC v143 和 Windows SDK 10.0.26100.0。在 Developer PowerShell 中运行与 GitHub Actions 相同的构建命令。

```powershell
New-Item -ItemType Directory -Path wfx -Force | Out-Null
msbuild sftpplug.vcxproj /t:Build /p:Configuration=Release /p:Platform=Win32 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0.26100.0
msbuild sftpplug.vcxproj /t:Build /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0.26100.0
```

构建输出为 `wfx/sftpplug.wfx` 和 `wfx/sftpplug.wfx64`。工作流在推送、拉取请求或手动触发时构建两种版本，并用 `pluginst.inf` 生成可供 Total Commander 安装的下载包。

## 发布 Release

将新 Git tag 推送到 GitHub 后，工作流会在两种插件构建成功时为该 tag 创建 Release，并上传 `sftpplug-windows.zip`。分支推送、拉取请求、手动触发和更新已有 tag 只生成构建产物。
