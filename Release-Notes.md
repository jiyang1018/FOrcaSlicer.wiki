# Release Notes

Every FOrcaSlicer release, with its notes and downloads, is published on the Releases page:

> https://github.com/jiyang1018/FOrcaSlicer/releases

The current release is **v2.3.2-fos.8.5.6**.

## Changelog

- **v2.3.2-fos.8.5.6**: First release with a macOS build - a universal (Intel + Apple Silicon) DMG, macOS 12 or later. No slicing changes; also finishes the macOS app rename and unifies user data under a single FOrcaSlicer directory on both platforms.
- **v2.3.2-fos.8.5.5**: An object's filament is now its outer wall - objects always carry a concrete filament (the "Global"/"Default" fallback is gone), the right-click menu is now "Unify Object Filaments", and the per-nozzle process panel scales correctly on mixed-DPI monitors.
- **v2.3.2-fos.8.5.4**: New objects fall back to the global feature assignment instead of being forced onto Filament 1 (the per-object label "default" is now "Global"), plus a large Simplified Chinese translation pass.
- **v2.3.2-fos.8.5.3**: Per-nozzle line widths now apply as soon as you create a mixed-nozzle PTP (previously a known issue).
- **v2.3.2-fos.8.5.2**: Fixed a crash when adding the Snapmaker U1 on a fresh install (8.5 regression).
- **v2.3.2-fos.8.5.1**: Per-nozzle line width now applies to painted color patches (8.5 regression).

See [Known Limitations](Known-Limitations) for what does not work yet, and [Download and Install](Download-and-Install) to get started.
