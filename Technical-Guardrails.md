# Technical Guardrails

FOrcaSlicer deliberately blocks, disables, or auto-corrects a handful of things. None of them are arbitrary. This page explains each one, so that when the software tells you no, you know why.

---

## The Setup Wizard Is Skipped

**What you see:** FOrcaSlicer starts straight into the workspace. No first-run wizard.

**Why:** The Snapmaker wizard requires a Snapmaker account login and, once logged in, downloads the current Snapmaker preset set from Snapmaker's server. Those presets are built for a newer Snapmaker Orca release than the codebase FOrcaSlicer forked from. They have not been tested against the current FOrcaSlicer release, and may cause compatibility issues.

FOrcaSlicer ships with the **Snapmaker U1 profile bundle** built in - 02.02.55.03 as of 8.6.1, refreshed on first launch of a new version. Since 8.6.1 that refresh also removes files that were dropped from the bundle, so stray duplicates no longer accumulate. There is nothing the wizard needs to fetch.

---

## System Preset Sync Is Disabled by Default

**What you see:** Automatic preset sync is off in Preferences.

**Why:** Same reason. Left on, sync may quietly pull down incompatible or untested presets in the background - with the result that a working install breaks a day later for no visible reason. Keeping those presets working is beyond the scope of the FOrcaSlicer release. This was a real failure mode on fresh installs before it was disabled.

**Should you turn it on?** No. If you need a preset FOrcaSlicer does not have, build it as a custom preset instead.

---

## Foreign Presets (Bambu, Generic, Other Machines)

**What you see:** FOrcaSlicer will open a project or preset from another printer without crashing. It may not slice it usefully.

**Why:** A preset from a non-U1 machine has no values for any of the settings FOrcaSlicer added - outer wall loops, inner wall filament, color patch settings, per-nozzle diameters. Earlier versions read those missing values and crashed outright, on the Multimaterial tab, when adding a printer, and elsewhere.

Those crashes are fixed: missing FOS settings now fall back to safe defaults rather than dereferencing nothing. But a Bambu preset opened in FOrcaSlicer is still a Bambu preset. Treat it as a starting point to read, not a profile to print from.

---

## The Outer Wall Nozzle Cannot Use Color Patch

**What you see:** Select the nozzle that is assigned as Outer Wall in the paint gizmo, and the **Color Patch** button is grayed out with a tooltip. The extruder stays in Original mode.

**Why:** Color Patch means *"this color occupies the outermost N loops of the surface."* The Outer Wall nozzle already occupies the outermost loops of the entire model - that is its definition. Color Patch on the OW nozzle would be asking the slicer to do what it is already doing.

The guard compares the selected painting extruder against the extruder assigned to `wall_filament`. If they match, Color Patch is unavailable for that extruder.

**What to do instead:** assign the color you want as a patch to a *different* nozzle - one not carrying the outer wall - and paint with that. See [Color Patch](Color-Patch).

---

## Process Presets Are Selected per Nozzle

**What you see:** Each nozzle carries its own process preset (PRP). Rather than a single dropdown filtered by Nozzle 1's diameter, the **Quality** and **Speed** pages give each nozzle its own tab, and every feature is sliced with the line width and speed of the nozzle that prints it. The rows and tabs follow the printer's declared nozzle count - four on a U1, but there is no upper bound.

**An object's filament is its outer wall:** an object always carries a concrete filament - its **outer wall** - and its features otherwise follow the global **Filament for Features** assignment. There is no separate object "default"/"Global" fallback, so nothing silently pulls an unused nozzle into the print. To put a whole object on one filament, right-click it in the **Objects** list and choose **Unify Object Filaments** (or set it from the object settings window). The steps are in [First Launch](First-Launch).

**Why:** Line width and speed are resolved per nozzle (as of 8.5), and since 8.6 so is the **first layer line width** - it used to be one global value, so on a machine with 0.2 and 0.8 mm heads fitted layer 1 was extruded at the same width through both. Layer height and initial layer height are the remaining exception - they stay a single global value bounded by the smallest nozzle in use, covered in the section below and in [Known Limitations](Known-Limitations).

---

## A Used Filament Must Be Mapped to a Nozzle

**What you see:** Slicing stops with a message listing every filament that the print uses but that is not wired to any nozzle in the [filament to nozzle map](Filament-to-Nozzle-Map) - and, for each, *how* it is used: painted on the model, a Filament for Features setting, an object or part filament, a height range, support, the prime tower, or a filament change in custom G-code.

![Slicing refused: a filament used by the print is not assigned to any nozzle](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/supply_systems/capacity_guard_1.png)

**Why:** Before 8.6 a filament with no nozzle silently inherited Nozzle 1's diameter and offsets and printed with them. That is the same class of bug as the support fallback below - a path built for one nozzle handed to another - so it is refused rather than guessed. Open the map and wire the filament, or take it out of the print.

---

## The Map Must Agree With the Hardware

**What you see:** Slicing stops when the filament to nozzle map asks for something the machine cannot physically do. Which check runs depends on whether a [supply system](Supply-Systems) is configured:

| Setup | What is required |
|---|---|
| No supply system | A filament must be mapped to the nozzle that will actually print it, or to one of the same diameter. |
| Supply system, wiring not declared | The diameter a filament was sliced for must exist on some nozzle. |
| Supply system, wiring declared | Additionally, no more filaments may demand a diameter than the wiring can physically load at once. |

![Slicing refused: filaments 2 and 4 swap nozzles of different diameters in the map (no supply system); the message lists, for each filament, the nozzle it is mapped to and the nozzle that prints it](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/filament_to_nozzle_map/map_vs_hardware_guard.png)

![Slicing refused: four filaments demand a 0.2 mm nozzle but the supply layout can only load two](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/supply_systems/capacity_guard_2.png)

**Why:** Without a supply system the G-code tool number is still the filament number, so Filament 3 is extruded by the third head no matter what the map says - the map only chooses which nozzle's *settings* it is sliced with. A filament mapped to a 0.4 mm nozzle but printed by the 0.2 mm head would lay 0.42 mm beads through a 0.2 mm hole. With a supply system the system re-routes each filament to a head carrying the diameter the file declares, so the question becomes whether such a head exists and, once the wiring is known, whether enough spool positions reach it. The message spells out the counts: *4 filaments are sliced for a 0.2 mm nozzle, but this supply layout can only load 2 of that diameter.*

---

## Synced / Desynced: The Nozzle Panel Toggle

The nozzle panel has a **Synced / Desynced** toggle (named **Mixed mode** before 8.6.3), and it changes what happens when you edit a nozzle diameter.

| Toggle | Change a nozzle diameter | Result |
|---|---|---|
| **Synced** | Confirmation dialog appears | All four nozzles sync to the chosen diameter, and the printer preset switches to the matching stock U1 preset |
| **Desynced** | No dialog | Only that nozzle changes. The others are untouched |

Desynced is no longer inferred purely from the diameters: since 8.6.3 it can be on with four *identical* nozzles, so same-size nozzles can carry different process presets, and the choice is stored in the printer profile - it survives a restart and a printer switch.

Switching to **Synced** while the nozzles have differing diameters raises a confirmation, because the plate will be re-sliced for a single diameter. Since 8.6.3 this can never rewrite a custom profile: choosing *Save* at the prompt switches you to the matching stock profile - named before you confirm - and leaves your own profile exactly as it was. (Before 8.6.3 this path could overwrite a custom mixed profile with the synced diameters.)

FOrcaSlicer also switches to Desynced on load if the printer preset already has differing diameters.

![The full Desynced-to-Synced flow - 1: the Synced / Desynced toggle; 2: the confirmation dialog naming the diameter to sync to and the stock profile it will switch to; 3: the usual unsaved-changes prompt afterwards, with the custom profile kept intact](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/desynced_to_synced_flow.jpg)

---

## Support and the Wipe Tower Need an Explicit Choice Under Mixed Nozzles

**What you see:** When your nozzle diameters differ, the **Support/raft base**, **Support/raft interface**, and **Wipe tower wall** dropdowns (the last named **Wipe tower** before 8.6.4 - it only ever controlled the tower's wall) offer **Custom** at the top of the filament list instead of "Default". Choose a specific filament, or choose Custom and tick the nozzles the job may use. Slicing under Custom with no nozzles ticked is refused, and the message names the setting:

> Mixed nozzle sizes are in use, so support cannot be printed by whichever filament happens to be loaded. Select a filament for Support/raft base, or select the nozzles it may use.

with matching messages for Support/raft interface and Wipe tower wall. (Up to 8.6.3 there was no Custom entry: the dropdowns showed "Empty", and picking a filament was the only way past the guard.)

**Why:** "Default" means *whichever filament is already loaded prints this*. Under mixed nozzles that is not a safe choice. Support paths are generated once, at slicing time, with a single flow; the tool is not chosen until G-code export, where it can be reassigned onto already-generated extrusions that nothing re-renders. A path built for a 0.2 mm nozzle could be handed to a 0.8 mm nozzle. Silently landing on Nozzle 1 is exactly the bug this guard prevents, so the slicer deliberately does **not** make the choice for you.

On a uniform-nozzle machine "Default" behaves exactly as before, and none of this appears. An older project may open with no choice made; the refusal message names the setting it needs.

**Choosing the exact nozzles (8.6.4):** choosing **Custom** enables the nozzle list below the dropdown - **Base nozzles**, **Interface nozzles**, **Wipe tower wall nozzles** - one row per physical nozzle with its diameter; the field reads back your choice, e.g. `3, 4 (0.4)`. The selection is over **nozzles, not filaments**, and works whether the panel is Synced or Desynced - it exists for the case of four same-size nozzles where one carries a filament you would rather not spend on support. All nozzles in one selection must share a diameter (support is generated with a single flow, and the tower wall prints at one width), so ticking a nozzle greys out every other diameter, and slicing refuses a selection that breaks the rule, naming the nozzles. Your choice outranks tool-change efficiency: a picked nozzle is used for that job on every layer, first layer included, and a tower-wall nozzle not otherwise used on the plate still prints the tower.

![Custom nozzle selection for support: base and interface each pick nozzles, and ticking a 0.6 nozzle greys out the other diameters](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/custom_selection_support.jpg)

![Custom nozzle selection for the wipe tower wall: nozzles 3 and 4 (0.4) ticked, the 0.6 nozzle greyed out, the field reading back 3, 4 (0.4)](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/custom_selection_wiper_tower.jpg)

---

## A Support Interface in a Different Material Gets 0 Z Distance

**What you see:** When the **Support/raft interface** filament is a different material type from the object's outer wall filament - a PETG interface under a PLA part, for example - FOrcaSlicer sets **Top Z distance** and **Bottom Z distance** under **Support -> Advanced** to **0** and tells you so, naming both filaments and the values they had before.

Before: the interface is on **Default**, and both Z distances are at 0.2 mm - one layer.

![Support tab before: Support/raft interface on Default, Top Z distance and Bottom Z distance at 0.2 mm](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/support_z_distance_layer_height.png)

After choosing a TPU interface under a PLA outer wall:

![The Support Z distance changed message naming TPU and PLA and the previous 0.20 mm values, with Top Z distance and Bottom Z distance now 0](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/support_z_distance_zero.png)

**Why:** A support interface in a second material is a release layer. It separates from the part because the two materials do not bond, so it has to touch the part - any Z gap only makes the underside rougher. With the same material on both sides the gap is what makes the support removable, so it stays.

**When it happens:** when you change the support interface filament, the outer wall filament, **Enable support**, or the raft layers - in the global process settings or in an object's own settings - while support or a raft is on. It compares the material type (PLA, PETG, ...), not the filament slot: two slots of the same material do not trigger it, and the interface's **Default** (no tool change) never does. If both gaps are already 0 nothing is shown.

**Want a gap anyway?** Set the two values back after the message. The check only runs when one of the settings above changes.

---

## Nozzle Arrangement Must Be Verified Before Printing

**What you see:** After slicing a mixed-nozzle plate, the **Print** and **Export G-code file** buttons - and **Send to multiACE** when a supply system is configured - stay disabled until you click **Verify nozzle sizes** and confirm that the arrangement shown on screen matches the nozzles physically installed on your printer. Since 8.6.3 a **Verified until restart** checkbox below the Verify button keeps the confirmation for the rest of the session; switching to a different printer profile clears it, because a verification vouches for *that* profile only.

**Why:** The sliced file bakes in which nozzle prints each feature, by diameter. Since 8.6 it also carries the machine's physical nozzle diameters in the header (`fos_physical_nozzle_diameter`), so a supply system can make the same comparison on its side. If the physical arrangement differs from the slice - say the file expects 0.2 / 0.4 / 0.6 / 0.8 but the machine is set 0.4 / 0.4 / 0.4 / 0.2 - the wrong nozzle prints the wrong feature. The guard forces a deliberate check that the slice matches the hardware before it can leave the slicer. If they do not match, the slicer shows an error and names the mismatch; switch to the correct arrangement to clear it.

**Known gap:** the **Verify nozzle sizes** button gates the **Export G-code file** button, but it does **not** gate the **Export G-code...** menu option, which can still export without the check. This is a known limitation. In practice it is harmless: the Snapmaker U1 firmware does not allow mixing nozzle sizes, so a mixed-nozzle G-code file exported that way cannot be printed on the machine anyway. See [First Launch](First-Launch) for the full slice-and-print flow.

---

## Line Widths Are Absolute Millimeters, Not Percentages

**What you see:** The U1 process presets specify line widths in mm (`0.42`), not as a percentage of nozzle diameter (`105%`).

**Why:** A percentage line width resolves against *one* nozzle diameter. In a mixed-nozzle print there is no single nozzle diameter for it to resolve against - the perimeter generator runs in the outer wall nozzle's context, so a percentage would silently apply the OW nozzle's diameter to extrusions being made by a completely different nozzle.

If you build a custom process preset, keep line widths in mm. A percentage will not error; it will just quietly produce wrong flow on every nozzle but one.

---

## Layer Height Is Bounded by the Smallest Nozzle in Use

**What you see:** All four nozzles print at one shared layer height, and you cannot raise it above what the smallest nozzle **in use** can handle. Layer height and initial layer height are a single global setting, shown below the per-nozzle tabs. If your input value is outside the layer height range of the smallest nozzle diameter in use, you get an auto-adjust prompt. That range is set in the PTP, and is usually 0.3x to 0.7x of the nozzle diameter.

![Entering a layer height value](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/input_layer_height.jpg)

If you choose **Adjust**, the value is set to the lowest or highest bound of the range.

![Layer height auto-adjusted to the nearest bound](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/auto_adjusted_layer_height.jpg)

If your input is larger than the smallest nozzle diameter in use, you get an error that refuses to print.

![Layer height exceeding the nozzle diameter is rejected](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/technical_guardrails/exceed_nozzle_diameter.jpg)

**Why:** Today, the object is sliced on a single layer grid. Every nozzle prints on that grid. The grid's spacing must be printable by every nozzle using it - which means the smallest one in use sets the ceiling. The limit follows your assignments: drop the 0.2 mm nozzle from the print and the allowed range opens up. Note that the object's own filament counts as "used" - an object left on the 0.2 mm nozzle in the object list keeps the ceiling low even if every feature is assigned to larger nozzles.

This is the single largest constraint in FOrcaSlicer, and lifting it is the current focus of development: giving each nozzle its own layer height inside one object, so the 0.8 mm nozzle can lay 0.6 mm layers of infill while the 0.2 mm nozzle lays 0.1 mm layers of outer wall. That work is in progress and is not in this release.
