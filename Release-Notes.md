# Release Notes

Every FOrcaSlicer release, with its notes and downloads, is published on the Releases page:

> https://github.com/jiyang1018/FOrcaSlicer/releases

The current release is **v2.3.2-fos.8.6.0**.

## Changelog

- **v2.3.2-fos.8.6.0**: The 8.6 release; includes both 8.5.7 betas. New **filament to nozzle map** - any filament can be wired to any nozzle and is sliced for that nozzle's line width, speed and flow, with the filament dropdowns filtered to match. New **multi-material supply support** starting with **multiACE** - mode, units and toolheads under Printer settings -> Machine -> Accessory, **Read from printer**, **Send to multiACE**, and the physical nozzle diameters written into every G-code header. New **translucent filaments** (a Translucent flag and percentage, checkered swatches in the map, a Solid | Translucent preview switch) and a **HEX** field in the filament color dialog. Three slicing guards: first layer line width now follows each nozzle instead of one global value; slicing refuses a used filament with no nozzle, naming how it is used; and refuses a map the hardware cannot load, with counts. Fixed a permanent repaint loop from the 8.5 tab strips that burned a full CPU core and made 3mf loading crawl (also fixes those tabs in dark mode), project import no longer floods the UI, a project with more filaments than nozzles no longer reopens as a 20-nozzle printer, the map is no longer empty on a fresh start, and nozzle-panel flicker during preset changes is gone. See [Filament to Nozzle Map](Filament-to-Nozzle-Map) and [Supply Systems](Supply-Systems).

  ![The update checker offering 8.6.0, with the release notes in the dialog](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/release_notes/update_checker.png)

- **v2.3.2-fos.8.5.7-beta.2**: Update notification - FOrcaSlicer checks for new releases at startup and on demand, with a stable-only option and Skip this version. Snapmaker profile bundle updated to 02.02.55.02 (per-nozzle 0.2 / 0.6 / 0.8 variants for many filaments, new PETG Translucent, PLA Translucent, PLA Glow, PLA Marble and PLA Full Spectrum). Four settings that were silently discarded on every preset load are repaired, and the `contains incorrect keys` log flood is gone.
- **v2.3.2-fos.8.5.7-beta.1**: Per-nozzle process presets for any nozzle count - the per-nozzle rows and the Quality / Speed tabs follow the printer's declared nozzle count instead of stopping at four, and the tab strips no longer need a page switch to appear after adding a printer.
- **v2.3.2-fos.8.5.6**: First release with a macOS build - a universal (Intel + Apple Silicon) DMG, macOS 12 or later. No slicing changes; also finishes the macOS app rename and unifies user data under a single FOrcaSlicer directory on both platforms.
- **v2.3.2-fos.8.5.5**: An object's filament is now its outer wall - objects always carry a concrete filament (the "Global"/"Default" fallback is gone), the right-click menu is now "Unify Object Filaments", and the per-nozzle process panel scales correctly on mixed-DPI monitors.
- **v2.3.2-fos.8.5.4**: New objects fall back to the global feature assignment instead of being forced onto Filament 1 (the per-object label "default" is now "Global"), plus a large Simplified Chinese translation pass.
- **v2.3.2-fos.8.5.3**: Per-nozzle line widths now apply as soon as you create a mixed-nozzle PTP (previously a known issue).
- **v2.3.2-fos.8.5.2**: Fixed a crash when adding the Snapmaker U1 on a fresh install (8.5 regression).
- **v2.3.2-fos.8.5.1**: Per-nozzle line width now applies to painted color patches (8.5 regression).

See [Known Limitations](Known-Limitations) for what does not work yet, and [Download and Install](Download-and-Install) to get started.
