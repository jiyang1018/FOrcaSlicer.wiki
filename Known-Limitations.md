# Known Limitations

Current as of **v2.3.2-fos.8.6.7**.

This is a complete list, including items with no fix scheduled. Where a workaround exists, it is given. Nothing here is a crash - every item below is a limitation you can work around or live with.

---

## Slicing

### Layer height is shared across all four nozzles
Layer height and initial layer height are a single global setting. All nozzles print on one layer grid, and the grid is bounded by the **smallest nozzle you actually use** - so you cannot ask a 0.2 mm tip to lay a 0.6 mm layer. A 0.2 mm outer wall nozzle forces the whole print to a fine layer height even though the 0.8 mm nozzle could lay much thicker layers. The limit follows your assignments: use only larger nozzles and the allowed range opens up. In Desynced mode a note above the Nozzle 1 row states the practical consequence: only Nozzle 1's process preset affects layer height (8.6.4).

Note that a per-object filament counts too - an object's filament is its **outer wall**. If the allowed layer height looks too low, check each object's filament in the object list, not just the **Filament for Features** dropdowns - an object whose outer wall is on the 0.2 mm nozzle keeps the ceiling low even if the global assignments all use larger nozzles.

**Impact:** the speed benefit of a large infill nozzle is capped. You get the wider line and the faster speed, but not the taller layer.

**Status:** this is the central piece of work now in progress - per-nozzle layer heights within a single object. It is the reason FOrcaSlicer exists in its current form. Not in this release.

**Workaround:** none. Choose your smallest nozzle knowing it sets the layer height for everything.

---

### Thick internal bridges can extrude far taller than the layer height
With **Thick internal bridges** enabled, an internal bridge is extruded at a height of `nozzle diameter x the square root of the bridge flow ratio` with no clamp against the layer height. Under mixed nozzles this can be extreme: a 0.8 mm nozzle on a 0.1 mm layer produces a single 0.8 mm-tall extrusion - eight times the layer height - that overlaps the sparse infill beneath it.

**This is upstream OrcaSlicer behavior, not a FOrcaSlicer bug.** Stock Orca with uniform 0.8 mm nozzles at 0.24 mm layers produces the same 0.8 mm bridge (3.3x layer height) with the same overlap. Mixed nozzles change the magnitude, not the mechanism.

**Workaround:** disable **Thick internal bridges** when the solid infill nozzle is much larger than the layer height.

**Status:** a layer-height-aware clamp is under consideration.

---

### Filament flow limits still largely follow the Outer Wall nozzle
As of 8.5, **line width and speed are resolved per nozzle** - a large nozzle now gets both its wider line and its own speed, and support and the prime tower are sized per nozzle as well. As of 8.6 the [filament to nozzle map](Filament-to-Nozzle-Map) decides which nozzle each filament is sliced for, and the filament presets you are offered are filtered to that nozzle. The filament flow limits applied when slicing, however, still largely follow the **Outer Wall nozzle's** profile rather than each nozzle's own. A 0.8 mm nozzle assigned to sparse infill runs at its own line width and speed, but not necessarily at the full volumetric flow a 0.8 mm nozzle is capable of.

**Impact:** you get the wider line and the faster speed from a large nozzle, but not necessarily its full flow potential.

**Status:** planned. Tied to the same per-nozzle work as layer height.

---

### Support layer height follows Nozzle 1
Support line width and speed are now sized per nozzle (see the 8.4 support fixes in the release notes), but support **layer height** still follows Nozzle 1. A 0.8 mm nozzle assigned to support can be asked to print support at Nozzle 1's layer height.

**Status:** consistent with the shared layer grid above, and resolved by the same per-nozzle layer-height work.

---

### First-layer speed is global
Initial (first) layer **speed** is a single global value, not resolved per nozzle. The first-layer **line width** became per nozzle in 8.6 (it was global before, which put the same bead width through a 0.2 and a 0.8 mm head on layer 1); every other feature width and speed has been per nozzle since 8.5.

**Status:** low priority.

---

## Color Patch

### Curved surfaces may render as a solid infill pattern rather than shell loops
On spheres, cones, and cylinders, a Color Patch region may be filled using the top solid infill pattern instead of resolving into separate inner wall loops and infill. Flat-faced geometry is the tested and reliable case.

**Status:** under investigation. Lower priority given the U1's typical flat-faced use cases.

**Workaround:** none. Check curved-surface color patches in preview before committing to a print.

---

### CL=1 seam artifacts at arc endpoints
With seam position set to **Nearest** or **Aligned**, a single color loop can show a visible artifact where the loop closes on a curved surface.

**Workaround: set seam position to Random.** This resolves it.

**Status:** a dedicated seam geometry fix for CL=1 is planned.

---

### Top/bottom boundary staircase
Where a painted region wraps from a side wall onto a top or bottom face, the color boundary steps layer by layer rather than following a clean diagonal.

This is the same solid-shell propagation stock OrcaSlicer uses for any multi-material top shell - not a FOrcaSlicer regression.

**Status:** the intended fix is bisector-based separation, so the boundary follows the angle that splits the two surface normals, like a mitre joint. This requires the slicer to track which layers have given up area to a painted region. Planned, not started.

---

### Color patch may not update on a freshly painted object
Occasionally, a newly painted object does not reflect a mode change until you toggle it.

**Workaround: switch Original -> Color Patch once.** Low frequency.

---

## Filament Map and Supply Systems

### Filament arrangement is not optimized for you
FOrcaSlicer tells you when a map cannot work - a filament with no nozzle, a diameter the machine does not have, more filaments of one diameter than the supply wiring can load. Choosing which filament belongs on which nozzle for the fewest filament changes is still yours to make.

**Status:** automatic arrangement is planned for a later release.

---

### The translucency preview is a visual aid
The **Solid | Translucent** preview switch draws translucent filaments see-through at their own percentage, but it is not a render of how the print will look. Overlapping translucent paths in particular are approximate.

**Workaround:** use it to confirm which regions are on the translucent filament; judge appearance from a test print. **Status:** by design.

---

### Only multiACE is implemented
**Sidecar** appears in the **Supply system** dropdown but does nothing yet.

**Status:** planned.

---

### Only the U1 has been exercised on hardware
Printer profiles with 5 and 8 toolheads are verified in software only - preset assignment, per-nozzle behavior, and the resolved widths and speeds in the G-code.

**Status:** by design; FOrcaSlicer targets the U1.

---

## Layout Tools

### Nest does not revisit what it has placed
Nest places objects one at a time and tries many orders within a few seconds, but it never moves an object it has already placed to make room for another. On a very full plate a person can sometimes still fit one more part by hand.

**Status:** by design for now; a pass that nudges placed objects is a possible later improvement. See [Layout Tools](Layout-Tools).

### Support and brim room is only exact after slicing
Before a slice - or after any change that makes the last slice out of date - Nest estimates the support and brim of each object from the model and your settings, and says so in a notification. Tree support in particular can reach further than the estimate.

**Workaround:** slice the plate, then Nest again.

### A large part can be left off a plate it fits on
Seen on one machine during a long session: repeated **Nest** runs left a large part off the plate, while the same project nested correctly after a fresh start.

**Workaround:** restart FOrcaSlicer and Nest again.

**Status:** under investigation.

### The 0 Z distance check only runs when a setting changes
The automatic 0 Z distance for a support interface in a different material ([Technical Guardrails](Technical-Guardrails)) runs when you change the support interface filament, the outer wall filament, Enable support, or raft layers in the settings. It is not re-checked when you change a filament's material type in the filament settings, or when an object's filaments are changed from the right-click **Unify Object Filaments** menu or the object table.

**Workaround:** after such a change, check Top Z distance and Bottom Z distance under Support -> Advanced.

---

## Presets and UI

### The Export G-code menu option bypasses the nozzle-size guard
The **Verify nozzle sizes** check gates the **Print** and **Export G-code file** buttons, but it does not gate the **Export G-code...** menu option, which can export a file without the check.

**Impact:** minimal. The Snapmaker U1 firmware cannot print a mixed-nozzle file anyway, so a file exported this way still will not run on the machine.

**Status:** a minor fix to gate the menu option is planned.

### Hide online models needs a Home page FOrcaSlicer recognises
The Home page is a separate web component that can be updated on its own. The **Hide online models** checkbox is added to the Home page version each FOrcaSlicer release ships with. If an update ever replaces the Home page with a version FOrcaSlicer does not recognise, the checkbox does not appear and the online models show as usual.

**Status:** supporting a new Home page version needs a FOrcaSlicer update.

---

## Installation

### Drag-and-drop STL fails on a fresh machine
On a computer that has never had OrcaSlicer installed, dragging an STL onto the FOrcaSlicer window may do nothing.

**Workaround:** use **File -> Import**, which always works. Running stock OrcaSlicer once may fix it
- it appears to register the Windows shell handler - but this is not guaranteed.

**Status:** low priority. The cause is currently unknown.

---

## Printer

### The printer touchscreen cannot start a mixed-nozzle print
The Snapmaker U1 firmware does not yet support printing with mixed nozzle sizes. You can still send a mixed-nozzle project to print **directly from the slicer** - that path works. But once the project has been sent to the printer, you cannot use the printer's touchscreen to start a mixed-nozzle job: the firmware blocks it.

**Workaround:** send mixed-nozzle prints directly from FOrcaSlicer rather than starting them from the touchscreen.

**Status:** this requires Snapmaker to release firmware that lifts the guard. It is outside FOrcaSlicer's control.

---

## Platform

### Linux: new in 8.6.6, and no update notices yet
Windows, macOS and Linux builds are provided - the macOS build is a universal Intel + Apple Silicon DMG (macOS 12 Monterey or later), the Linux build a single AppImage (glibc 2.35 or newer). The Linux build does not yet show update notices; check the Releases page for new versions. It is new, so please report distribution-specific problems. See [Download and Install](Download-and-Install).

### Snapmaker U1 only
FOrcaSlicer is not tested against, and not intended for, any other printer.

---

## macOS

### The app is unsigned and unnotarized
The project has no Apple Developer certificate, so macOS blocks the first launch with "FOrcaSlicer can't be opened because Apple cannot check it for malicious software." The download is not damaged.

**Workaround:** after moving the app to Applications, clear the quarantine flag once - `xattr -dr com.apple.quarantine "/Applications/FOrcaSlicer.app"` - or open it via **System Settings -> Privacy & Security -> Open Anyway** (the Control-click bypass was removed in macOS 15). See [Download and Install](Download-and-Install).

**Status:** blocked on an Apple Developer certificate.

### Dark mode can render light-on-light on first launch
In dark mode, the notebook and nozzle-diameter labels can show as light text on a light-grey background the first time the app starts.

**Workaround:** switch the system appearance to light and back to dark - it corrects for the session.

**Status:** cosmetic, macOS only. The app reads the system appearance before its window exists and does not re-check it.

---

## Not Fully Validated

These work individually. Used together they are untested - they will not stop you, but verify your own combination before a long print.

- Mixed nozzles **and** Color Patch **and** several different feature extruders (outer wall, inner wall, solid infill, sparse infill all on different nozzles) all at once.

---

## Roadmap

In rough order of priority:

| Item | Status |
|---|---|
| Per-nozzle line width and speed | **Done in 8.5** |
| Per-nozzle support and prime-tower sizing | **Done in 8.4** |
| Choose the exact nozzles for support and the tower wall | **Done in 8.6.4** - the Custom entry |
| Session-long nozzle verification (Verified until restart) | **Done in 8.6.3** |
| Per-nozzle process preset (PRP) selection | **Done in 8.5**; any nozzle count since 8.5.7-beta.1 |
| Filament to nozzle map, sliced per mapped nozzle | **Done in 8.6** |
| Multi-material supply systems - multiACE | **Done in 8.6** |
| Per-nozzle first-layer line width | **Done in 8.6** |
| Per-nozzle layer height within one object | **In progress** - the current focus |
| Per-nozzle filament flow limits | Planned - tied to the per-nozzle layer-height work |
| Per-nozzle layer-height range on new presets | **Done in 8.6.3** - entering a diameter fills that nozzle's min/max |
| Per-nozzle first-layer speed | Low priority |
| Automatic filament arrangement (fewest filament changes) | Planned |
| Sidecar supply system | Planned |
| Mixed-nozzle printing from the U1 touchscreen | Blocked on Snapmaker firmware |
| Gate the Export G-code menu option behind nozzle verify | Planned - minor |
| Bisector color boundary (removes the staircase) | Planned |
| Dedicated seam geometry for CL=1 | Planned |
| Layer-height-aware clamp on thick internal bridges | Under consideration |
| Curved-surface Color Patch behavior | Under investigation |
| Drag-and-drop shell registration | Low priority - cause unknown |
| Linux build (AppImage) | **Done in 8.6.6** - update notices still to come |
| Layout tools - align, distribute, nest | **Done in 8.6.6** |
| Hide online models on the Home page | **Done in 8.6.7** |
| Faster first launch after the computer has been idle | **Done in 8.6.7** |
| Chinese localization of this wiki | Machine translated, human proof read |
