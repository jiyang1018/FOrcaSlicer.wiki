[English](Download-and-Install) | **简体中文**

# 下载与安装

## 下载

各版本发布在仓库的 **Releases** 页面。每个版本提供两个 Windows 包：

| 包 | 文件 | 适用场景 |
|---|---|---|
| **安装程序** | `FOrcaSlicer_Windows_Installer_V2.3.2-fos.8.5.exe` | 常规使用。会注册文件关联并创建桌面快捷方式。 |
| **便携版** | `FOrcaSlicer_Windows_Portable_V2.3.2-fos.8.5.zip` | 从 U 盘运行，或让 FOrcaSlicer 与已有安装相互隔离。 |

> **下载链接：** https://github.com/jiyang1018/FOrcaSlicer/releases

目前仅支持 Windows，没有 macOS 或 Linux 版本。

---

## 系统要求

- **打印机：** Snapmaker U1。FOrcaSlicer 未在任何其它机器上测试。
- **操作系统：** Windows 10 或 11，64 位。
- FOrcaSlicer 可与 Snapmaker Orca 并存而不冲突 —— 它使用自己的设置目录
  `%APPDATA%\FOrcaSlicer\`。

---

## 安装

### "Windows 已保护你的电脑"

运行安装程序时，Windows 会弹出 SmartScreen 警告。点击 **更多信息**，然后
**仍要运行**。

![FOrcaSlicer 安装程序的 Windows Defender 警告](https://raw.githubusercontent.com/jiyang1018/FOrcaSlicer/fos-8.5/docs/wiki-images/microsoft_defendder_FOS_warning.jpg)

这并非 FOrcaSlicer 特有。Snapmaker Orca 自己的安装程序也会产生同样的警告：

![Snapmaker Orca 安装程序的 Windows Defender 警告](https://raw.githubusercontent.com/jiyang1018/FOrcaSlicer/fos-8.5/docs/wiki-images/microsoft_defendder_SOS_warning.jpg)

### 安装路径

同意用户协议后，安装程序会询问安装位置。

![FOrcaSlicer 安装程序路径选择](https://raw.githubusercontent.com/jiyang1018/FOrcaSlicer/fos-8.5/docs/wiki-images/FOS_install_path.jpg)

你可以自由更改 —— 但请**让它与 Snapmaker Orca 的安装目录分开**。二者是相互独立的应用程序，
不应共用同一个文件夹。

---

## 下一步

装好 FOrcaSlicer 后，继续阅读 [首次启动](First-Launch.zh-CN)，了解一次性的首次运行提示，
以及如何设置混直径。

---

## 卸载

使用 **添加或删除程序**，或运行安装目录中的卸载程序。`%APPDATA%\FOrcaSlicer\` 中的设置会被保留；
删除该文件夹即可移除所有预设与偏好设置。
