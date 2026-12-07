# Total Commander SFTP Plugin

English · [简体中文](https://github.com/liuwentao/tcsftpplug/blob/main/README.zh-CN.md)

This project is based on Christian Ghisler's Total Commander SFTP plugin 3.20 beta 1 source release (`sftpplug_src_320b1.zip`). It adds support for the OpenSSH Authentication Agent built into Windows and retains PuTTY Pageant support. [Upstream source release](https://www.ghisler.ch/board/viewtopic.php?p=490424#p490424)

## Download and installation

Download `sftpplug-windows.zip` from this repository's **Releases**, or download the **sftpplug-windows** artifact from a successful run under **Actions → Build Windows plugin**. Open the downloaded ZIP in Total Commander to start installation. The ZIP contains `sftpplug.wfx` and `sftpplug.wfx64`. Total Commander loads the version that matches its architecture. [Total Commander plugin installation guide](https://www.ghisler.ch/wiki/index.php?title=Plugins#Plugin_installation)

The plugin loads `libssh2.dll` at runtime. The build package contains the plugin and its installation files. For a first-time installation, copy the matching runtime libraries from the original SFTP plugin package. Place the 32-bit library in the plugin directory and the 64-bit library in its `64` subdirectory. Windows OpenSSH authentication uses the `libssh2_userauth_publickey` export. [Original plugin download](https://www.ghisler.com/plugins.htm) · [libssh2 changelog](https://libssh2.org/changes.html)

## Using the Windows OpenSSH agent

1. Make sure the Windows OpenSSH client is installed. Enable and start the agent service in an elevated PowerShell session.

   ```powershell
   Set-Service -Name ssh-agent -StartupType Manual
   Start-Service -Name ssh-agent
   ```

2. From the same Windows account that runs Total Commander, load a key authorized by the server and confirm that it appears in the agent. Replace the private key path below with your own.

   ```powershell
   & "$env:WINDIR\System32\OpenSSH\ssh-add.exe" "$env:USERPROFILE\.ssh\id_ed25519"
   & "$env:WINDIR\System32\OpenSSH\ssh-add.exe" -l
   ```

3. Select **Windows OpenSSH** in the SFTP connection properties. The plugin connects directly to `\\.\pipe\openssh-ssh-agent`. Both agents can run at the same time. [Microsoft OpenSSH key management](https://learn.microsoft.com/windows-server/administration/openssh/openssh_keymanagement)

With **Automatic (OpenSSH first)** selected, the plugin tries Windows OpenSSH first. If the OpenSSH agent is unavailable or has no keys, the plugin tries PuTTY Pageant. Existing connections saved with automatic selection use the same order. Select **Windows OpenSSH** or **PuTTY Pageant** to use a specific agent. For password or key file authentication, select **No SSH agent**.

## Setting a default remote directory

In the SFTP connection properties, enter an absolute remote path such as `/home/lwt` in **Default remote directory**. Save the settings, disconnect any open session, and reopen the connection from the SFTP connection list.

The default directory takes precedence over any path in the server address. If the field is empty, the plugin uses the path in the server address when available and opens the remote root otherwise. In Quick Connect, the setting applies to the current connection only.

## Building locally

Install the **Desktop development with C++** workload in Visual Studio 2022, MSVC v143, and Windows SDK 10.0.26100.0. Run the same build commands as GitHub Actions in Developer PowerShell.

```powershell
New-Item -ItemType Directory -Path wfx -Force | Out-Null
msbuild sftpplug.vcxproj /t:Build /p:Configuration=Release /p:Platform=Win32 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0.26100.0
msbuild sftpplug.vcxproj /t:Build /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0.26100.0
```

The build outputs are `wfx/sftpplug.wfx` and `wfx/sftpplug.wfx64`. The workflow builds both versions on pushes, pull requests, and manual runs, and uses `pluginst.inf` to package them for installation in Total Commander.

## Publishing a release

When a new Git tag is pushed to GitHub and both plugin builds succeed, the workflow creates a release for that tag and uploads `sftpplug-windows.zip`. Branch pushes, pull requests, manual runs, and updates to existing tags only produce build artifacts.
