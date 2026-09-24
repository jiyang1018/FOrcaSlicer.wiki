# Download and Install

## Download

Builds are published on the **Releases** page of the repository. Each version provides Windows, macOS and Linux packages:

| Package | File | Use when |
|---|---|---|
| **Windows installer** | `FOrcaSlicer_Windows_Installer_V2.3.2-fos.8.6.6.exe` | Windows - normal use. Registers file associations and creates a desktop shortcut. |
| **Windows portable** | `FOrcaSlicer_Windows_Portable_V2.3.2-fos.8.6.6.zip` | Windows - running from a USB drive, or keeping FOrcaSlicer isolated from an existing install. |
| **macOS** | `FOrcaSlicer-2.3.2-fos.8.6.6-macos-universal.dmg` | macOS 12 (Monterey) or later, Intel or Apple Silicon - a universal build. |
| **Linux** | `FOrcaSlicer_Linux_V2.3.2-fos.8.6.6.AppImage` | 64-bit Linux with glibc 2.35 or newer - a single self-contained file. New in 8.6.6. |

> **Download link:** https://github.com/jiyang1018/FOrcaSlicer/releases

There is a macOS build (universal, Intel + Apple Silicon) alongside Windows, and since 8.6.6 a Linux build as a single AppImage.

### Verifying the download

Each release lists SHA-256 checksums for every package. Compare with:

```
certutil -hashfile FOrcaSlicer_Windows_Installer_V2.3.2-fos.8.6.6.exe SHA256   # Windows
shasum -a 256 FOrcaSlicer-2.3.2-fos.8.6.6-macos-universal.dmg                   # macOS
sha256sum FOrcaSlicer_Linux_V2.3.2-fos.8.6.6.AppImage                           # Linux
```

### Staying up to date

Since 8.6, FOrcaSlicer checks for new releases at startup and on demand (**Help -> Check for Update**) - see [First Launch](First-Launch). It never downloads or installs anything itself; the dialog opens the release page in your browser. The Linux build does not show update notices yet - check the Releases page for new versions.

---

## Requirements

- **Printer:** Snapmaker U1. FOrcaSlicer is not tested on any other machine.
- **OS:** Windows 10 or 11 (64-bit), macOS 12 (Monterey) or later, or 64-bit Linux with glibc 2.35 or newer (Ubuntu 22.04 and current releases of the other major distributions) and FUSE 2.
- FOrcaSlicer keeps its own settings directory and does not conflict with Snapmaker Orca - `%APPDATA%\FOrcaSlicer\` on Windows, `~/Library/Application Support/FOrcaSlicer/` on macOS, `~/.config/FOrcaSlicer/` on Linux.

---

## Installing (Windows)

### "Windows protected your PC"

When you run the installer, Windows will show a SmartScreen warning. Click **More info**, then **Run anyway**.

![Windows Defender warning on the FOrcaSlicer installer](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/microsoft_defendder_FOS_warning.jpg)

This is not specific to FOrcaSlicer. Snapmaker Orca's own installer produces the same warning:

![Windows Defender warning on the Snapmaker Orca installer](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/microsoft_defendder_SOS_warning.jpg)

### Install path

After the user agreement, the installer asks where to install.

![FOrcaSlicer installer path selection](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/FOS_install_path.jpg)

You are free to change this - but **keep it separate from your Snapmaker Orca install directory.** The two are separate applications and should not share a folder.

---

## Installing (macOS)

The macOS build is a universal DMG (Intel + Apple Silicon). Open it and drag **FOrcaSlicer** to **Applications**.

The app is **not signed or notarized** - the project has no Apple Developer certificate - so the first launch is blocked with "FOrcaSlicer can't be opened because Apple cannot check it for malicious software." That message is expected and does **not** mean the download is damaged. After moving the app to Applications, clear the quarantine flag once from Terminal:

```
xattr -dr com.apple.quarantine "/Applications/FOrcaSlicer.app"
```

Alternatively, try to open the app, then go to **System Settings -> Privacy & Security** and click **Open Anyway**. On macOS 15 and later this is the only route through the UI - Apple removed the old Control-click -> Open bypass.

![macOS System Settings - Privacy & Security, Open Anyway](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/download_and_install/mac_privacy_security.jpg)

---

## Installing (Linux)

The Linux build is a single AppImage - nothing to install. Make it executable and run it:

```
chmod +x FOrcaSlicer_Linux_V2.3.2-fos.8.6.6.AppImage
./FOrcaSlicer_Linux_V2.3.2-fos.8.6.6.AppImage
```

- **FUSE 2** is needed to run any AppImage. On Debian and Ubuntu it is the `libfuse2` package.
- **First launch on a minimal system:** if FOrcaSlicer fails to start because it cannot create its settings folder, `~/.config` does not exist yet. Create it once with `mkdir -p ~/.config`.
- The AppImage is built on Ubuntu 22.04, so it needs glibc 2.35 or newer.

---

## Upgrading From an Earlier FOrcaSlicer

Install over the existing version, or unzip the new portable build in place. Your presets and preferences are kept. A few things carry over in a form worth knowing about:

- **Stray duplicate profiles clean themselves up since 8.6.1.** Earlier releases carried 27 profile files that had been deleted from the project, and the 8.6.0 notes asked you to remove them by hand. That instruction is retired: on first launch of 8.6.1 or later the bundled profile folder is refreshed and the stray files are removed automatically. Your own saved presets live in a separate folder and are not touched.
- **One preset to double-check after 8.6.1.** The bundled `0.18 Standard @Snapmaker U1 (0.6 nozzle)` preset printed at 0.25 mm because of an inherited upstream defect; it now really prints at 0.18 mm. If you saved your *own* preset derived from it that carries its own layer height value, that value stays as you set it - open it once and check.
- **Projects saved before 8.6** carry a printer with one nozzle per filament. Re-save them once from 8.6; the filament to nozzle map inside them is read correctly either way.
- **Projects saved before 8.5.7-beta.2** load four settings at their defaults until saved once from this version: Color patch enabled, Color patch loops, Outer wall seam position, Inner wall max layer height. Those were being discarded on every preset load until beta.2 fixed it.
- **Coming from 8.5.7-beta.2 with a supply system configured:** re-enter the printer LAN IP once, and re-select the supply system - see [Supply Systems](Supply-Systems).

---

## Next steps

With FOrcaSlicer installed, continue to [First Launch](First-Launch) for the one-time first-run prompts and for setting up mixed nozzles.

---

## Uninstalling

**Windows:** use **Add or remove programs**, or run the uninstaller in the install directory.

**macOS:** drag **FOrcaSlicer** from Applications to the Trash.

**Linux:** delete the AppImage file.

Your settings directory is left in place either way - `%APPDATA%\FOrcaSlicer\` on Windows, `~/Library/Application Support/FOrcaSlicer/` on macOS, `~/.config/FOrcaSlicer/` on Linux. Delete that folder to remove all presets and preferences.
