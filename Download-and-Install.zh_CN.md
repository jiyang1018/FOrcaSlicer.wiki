# 下载与安装

## 下载

各版本发布在仓库的 **Releases** 页面。每个版本提供 Windows、macOS 和 Linux 安装包：

| 包 | 文件 | 适用场景 |
|---|---|---|
| **Windows 安装程序** | `FOrcaSlicer_Windows_Installer_V2.3.2-fos.8.6.7.exe` | Windows——常规使用。会注册文件关联并创建桌面快捷方式。 |
| **Windows 便携版** | `FOrcaSlicer_Windows_Portable_V2.3.2-fos.8.6.7.zip` | Windows——从 U 盘运行，或让 FOrcaSlicer 与已有安装相互隔离。 |
| **macOS** | `FOrcaSlicer-2.3.2-fos.8.6.7-macos-universal.dmg` | macOS 12（Monterey）或更高，Intel 或 Apple 芯片——通用版本。 |
| **Linux** | `FOrcaSlicer_Linux_V2.3.2-fos.8.6.7.AppImage` | glibc 2.35 或更新的 64 位 Linux——单个独立文件。8.6.6 新增。 |

> **下载链接：** https://github.com/jiyang1018/FOrcaSlicer/releases

除 Windows 外还提供 macOS 版本（通用，Intel + Apple 芯片）；自 8.6.6 起另提供 Linux 版本，为单个 AppImage 文件。

### 校验下载文件

每个发布版本都为所有安装包列出 SHA-256 校验和。可用以下命令比对：

```
certutil -hashfile FOrcaSlicer_Windows_Installer_V2.3.2-fos.8.6.7.exe SHA256   # Windows
shasum -a 256 FOrcaSlicer-2.3.2-fos.8.6.7-macos-universal.dmg                   # macOS
sha256sum FOrcaSlicer_Linux_V2.3.2-fos.8.6.7.AppImage                           # Linux
```

### 保持最新

自 8.6 起，FOrcaSlicer 会在启动时检查新版本，也可随时手动检查（**帮助 -> 检查更新**）——见 [首次启动](First-Launch.zh_CN)。它自己绝不会下载或安装任何东西；对话框只会在浏览器中打开发布页面。Linux 版本暂不提示更新——请在 Releases 页面查看新版本。

---

## 系统要求

- **打印机：** Snapmaker U1。FOrcaSlicer 未在任何其它机器上测试。
- **操作系统：** Windows 10 或 11（64 位）、macOS 12（Monterey）或更高，或 glibc 2.35 或更新、带 FUSE 2 的 64 位 Linux（Ubuntu 22.04 及其它主流发行版的当前版本）。
- FOrcaSlicer 使用自己的设置目录，与 Snapmaker Orca 并存而不冲突——Windows 上为 `%APPDATA%\FOrcaSlicer\`，macOS 上为 `~/Library/Application Support/FOrcaSlicer/`，Linux 上为 `~/.config/FOrcaSlicer/`。

---

## 安装（Windows）

### "Windows 已保护你的电脑"

运行安装程序时，Windows 会弹出 SmartScreen 警告，点击**更多信息**，然后**仍要运行**。

![FOrcaSlicer 安装程序的 Windows Defender 警告](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/microsoft_defendder_FOS_warning.jpg)

这并非 FOrcaSlicer 特有，Snapmaker Orca 自己的安装程序也会产生同样的警告：

![Snapmaker Orca 安装程序的 Windows Defender 警告](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/microsoft_defendder_SOS_warning.jpg)

### 安装路径

同意用户协议后，安装程序会询问安装位置。

![FOrcaSlicer 安装程序路径选择](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/FOS_install_path.jpg)

你可以自由更改——但请**让它与 Snapmaker Orca 的安装目录分开**。二者是相互独立的应用程序，不应共用同一个文件夹。

---

## 安装（macOS）

macOS 版本是一个通用 DMG（Intel + Apple 芯片）。打开它，把 **FOrcaSlicer** 拖到**应用程序**。

该应用**未签名、未公证**——本项目没有 Apple 开发者证书——因此首次打开会被阻止，并提示"无法打开 FOrcaSlicer，因为 Apple 无法检查其是否包含恶意软件"。这属于预期，**不**代表下载已损坏。把应用移到"应用程序"后，在终端执行一次以清除隔离标记：

```
xattr -dr com.apple.quarantine "/Applications/FOrcaSlicer.app"
```

或者先尝试打开应用，然后前往**系统设置 -> 隐私与安全性**，点击**仍要打开**。在 macOS 15 及更高版本中，这是界面上的唯一途径——Apple 已移除旧的"按住 Control 点按 -> 打开"方式。

![macOS 系统设置 - 隐私与安全性](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/mac_privacy_security.jpg)

---

## 安装（Linux）

Linux 版本是单个 AppImage 文件，无需安装。赋予执行权限后直接运行：

```
chmod +x FOrcaSlicer_Linux_V2.3.2-fos.8.6.7.AppImage
./FOrcaSlicer_Linux_V2.3.2-fos.8.6.7.AppImage
```

- 运行任何 AppImage 都需要 **FUSE 2**。在 Debian 和 Ubuntu 上即 `libfuse2` 软件包。
- **极简系统上首次启动：**如果 FOrcaSlicer 因无法创建设置文件夹而启动失败，说明 `~/.config` 尚不存在。执行一次 `mkdir -p ~/.config` 即可。
- 该 AppImage 在 Ubuntu 22.04 上构建，因此需要 glibc 2.35 或更新版本。

---

## 从较早的 FOrcaSlicer 升级

直接在现有版本上安装，或将新的便携版解压覆盖即可。你的预设和偏好设置都会保留。有几件事的沿用方式值得了解：

- **多余的重复配置文件自 8.6.1 起会自行清理。**更早的版本携带 27 个已从项目中删除的配置文件，8.6.0 的说明曾请你手动删除它们。该步骤已作废：首次启动 8.6.1 或更高版本时，内置配置文件夹会被刷新，多余文件自动移除。你自己保存的预设位于单独的文件夹，不会被触碰。
- **8.6.1 之后有一个预设值得复查。**内置的 `0.18 Standard @Snapmaker U1 (0.6 nozzle)` 预设因继承自上游的缺陷，实际按 0.25 mm 打印；现在它真正按 0.18 mm 打印。如果你曾基于它保存过*自己的*预设并带有自己的层高值，该值会保持你所设——请打开检查一次。
- **8.6 之前保存的项目**携带的是每种耗材各占一个挤出口的打印机。请用 8.6 重新保存一次；无论重存与否，项目内的耗材到挤出口映射都能被正确读取。
- **8.5.7-beta.2 之前保存的项目**中有四项设置会以默认值加载，直到用本版本保存一次：仅外壳着色开关、着色区域路径数、外墙接缝位置、内壁最大层高。在 beta.2 修复之前，它们在每次预设加载时都会被丢弃。
- **从配置过供料系统的 8.5.7-beta.2 升级：**请重新输入一次打印机局域网 IP，并重新选择供料系统——见 [供料系统](Supply-Systems.zh_CN)。

---

## 下一步

装好 FOrcaSlicer 后，继续阅读 [首次启动](First-Launch.zh_CN)，了解一次性的首次运行提示，以及如何设置混直径。

---

## 卸载

**Windows：** 使用**添加或删除程序**，或运行安装目录中的卸载程序。

**macOS：** 把**应用程序**中的 **FOrcaSlicer** 拖到废纸篓。

**Linux：** 删除该 AppImage 文件即可。

无论哪种方式，你的设置目录都会被保留——Windows 上为 `%APPDATA%\FOrcaSlicer\`，macOS 上为 `~/Library/Application Support/FOrcaSlicer/`，Linux 上为 `~/.config/FOrcaSlicer/`。删除该文件夹即可移除所有预设与偏好设置。
