# WOX

WOX 是基于 RustDesk 1.5.3 的局域网 1 对 1 远程控制客户端，目标是 Mac → Windows、Windows → Mac、Mac → Mac。没有中央服务器和订阅费。屏幕、键鼠、多屏切换及独立文件传输窗口沿用 RustDesk；WOX 用 SSH 隧道保护直连流量。

## 操作流程

1. 两台电脑在同一普通 Wi-Fi 下安装并运行 WOX。被控端首次需要开启系统远程登录服务，并授予 WOX 系统要求的录屏、辅助功能等权限。Windows 10 的 SSH 服务若未安装，可在本机管理员 PowerShell 运行 `tools/windows-enable-ssh.ps1`；Mac 在“系统设置 → 通用 → 共享”开启“远程登录”。
2. 被控端 WOX 显示本机 ID 和首次配对验证码。输入本机系统登录密码并点击“启用无人值守”。密码用于配置 WOX 的永久接入密码；WOX 不在界面上显示它。
3. 控制端输入对方 ID 和系统登录密码，选择“远程控制”或“传输文件”，点击“连接”。首次连接会要求对照被控端显示的验证码。确认后 WOX 使用系统凭据库保存解锁凭据，授权本机 SSH 密钥并记住设备。之后仅需点“连接”。

ID 只用于同一局域网发现设备；首次核对的 SSH 主机指纹才是设备身份依据。设备 IP 变化时会重新发现并核对已记住的指纹。WOX 的桌面传输只监听目标机本地回环地址，控制端通过 SSH 隧道访问。请勿绕过隧道使用 RustDesk 直连地址。

## 当前验证状态

- Mac 端 Rust 核心与 Flutter 界面可构建；`link/` 单元测试通过；本机 Keychain 和隔离 SSH 隧道已验证。
- Windows 端安装包、OpenSSH 安装及凭据管理器未进行实机验证。跨设备远控、文件传输、锁屏/UAC、FileVault 重启解锁仍需 Mac 和 Windows 实机验收。因此当前构建属于开发预览版，不应当宣称这些目标已经完成。
- Windows 上的“首次启用”涉及管理员权限，无法只凭对方 ID 和密码在被控端零配置完成。首次安装后，日常连接流程才是 ID + 密码或记住设备后一键连接。
- 同一 Wi-Fi 若开启客户端隔离，局域网发现与连接均不可用。被控 Mac 断电或合盖时，Wi-Fi 可用性取决于系统和硬件；FileVault 预启动远程解锁尚未实机验证。

## Windows x64 安装包构建

仓库根目录的 `.github/workflows/build-windows-x64.yml` 使用 Windows 构建机生成 `wox-1.5.3-install.exe`，并把它作为 GitHub Actions 构建产物保存。源码压缩包位于工作区的 `WOX-Windows-CI-source.tar.gz`。构建产物必须由 Windows 运行器实际生成、校验哈希后才能交付；目前尚无 Windows 可执行安装包。此构建未配置代码签名证书，生成的预览版安装包将是未签名文件。

## 源码与许可

`link/` 是 WOX 加密通道工具；`upstream/rustdesk-master/` 是桌面核心与 Flutter 客户端。改造组件遵循 RustDesk 的 AGPL-3.0 许可证；分发修改版时需履行对应源码公开义务。
