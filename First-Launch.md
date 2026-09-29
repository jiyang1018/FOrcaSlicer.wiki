# First Launch

The first time you start FOrcaSlicer there are a few one-time prompts to clear and a couple of settings to choose, then a short walkthrough for setting up mixed nozzles. If you have not installed yet, start with [Download and Install](Download-and-Install).

---

## 1. The Update Prompt Is FOrcaSlicer's Own

Since 8.6, FOrcaSlicer checks for **FOrcaSlicer** releases at startup and on demand from **Help -> Check for Update**. The dialog still carries the inherited title "New version of Snapmaker Orca", but what it offers is a FOrcaSlicer release, with that release's notes in the body.

![The update notification dialog](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/check_for_updates.png)

- **Download** opens the release page in your browser. FOrcaSlicer never downloads or installs anything itself.
- **Check for stable updates only** controls whether pre-releases (betas) are offered.
- **Skip this version** on the startup prompt suppresses that one version without turning checking off.

The check uses GitHub and falls back to a self-hosted server on networks where GitHub is blocked.

> On 8.5.6 and earlier the prompt offered a *Snapmaker Orca* update instead, which is not a FOrcaSlicer release; the advice then was to skip it. That no longer applies.

---

## 2. The Setup Wizard Is Skipped

FOrcaSlicer does not run the Snapmaker startup wizard. The wizard requires a Snapmaker account login, and the presets it downloads are from a newer Snapmaker release that this codebase cannot read.

FOrcaSlicer ships with the **Snapmaker U1 profile bundle built in** (02.02.55.03 as of 8.6.1, brought up from the 2.3.1-era set and refreshed on first launch). There is nothing the wizard could fetch that you need.

Automatic system preset sync is also disabled by default, for the same reason. Leave it off. See [Technical Guardrails](Technical-Guardrails) for the full explanation.

---

## 3. Choose Your Region

Open **Preferences**.

![Opening Preferences from the menu](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/menu_preferences.jpg)

Select your language and region.

![Language and region preferences](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/choose_region.jpg)

While you are in here: you can also choose **which mouse button drags to rotate, which pans, and which is unassigned.** This is a FOrcaSlicer addition, not in Snapmaker Orca.

---

## 4. Add the Printer if It Is Not Listed

If **Snapmaker U1** does not appear in the printer dropdown, click here:

![Add printer button](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/add_printer.jpg)

and select Snapmaker U1.

![Choosing the Snapmaker U1 printer](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/choose_U1.jpg)

---

## 5. Setting Up Mixed Nozzles

**Please follow the steps below carefully:**

1. In the sidebar **Nozzle** panel, switch the **Synced / Desynced** toggle (named **Mixed mode** before 8.6.3) to **Desynced** and confirm. Set each of Nozzle 1 - Nozzle 4 to its physical diameter (0.2 / 0.4 / 0.6 / 0.8 mm in this example). The panel shows one row per nozzle the printer preset declares - four on a U1.
2. Open **Printer setting** window.
3. Click **Save current Machine** next to printer preset (PTP) dropdown.
4. Input a PTP name reflecting your nozzle arrangement (recommended), and click **OK**.

![Setting up the process preset and nozzle diameters](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/setup_PTP.jpg)

5. Assign roles in **Print Settings -> Multimaterial -> Filament for Features**: Outer walls, Inner walls, Infill, Solid infill.
6. If you use support or a prime tower, pick a filament for **Support/raft base**, **Support/raft interface**, and **Wipe tower wall** (named **Wipe tower** before 8.6.4) in the same panel. Since 8.6.4 each of the three also offers **Custom** at the top of its filament list, which lets you tick the exact nozzles allowed for that job - see [Technical Guardrails](Technical-Guardrails). Under mixed nozzles these no longer fall back to Nozzle 1 silently - slicing is refused until you pick a filament or nozzles, and the message names the setting that needs one. (Projects saved before 8.4 may open with no choice made for the same reason.)
7. Check the **filament to nozzle map** - the **Map filaments to nozzles** icon in the **Filament Pool** header. On a fresh project it is the obvious one, Filament 1 on Nozzle 1 and so on, and you can leave it alone. It matters as soon as you add more filaments than nozzles or connect a supply system. -> [Filament to Nozzle Map](Filament-to-Nozzle-Map)

With **Desynced** on, each nozzle is independent - set four different diameters and assign each feature to whichever nozzle suits it. Since 8.6.3, Desynced also works with four *identical* diameters, so same-size nozzles can carry different process presets, and the choice is stored in the printer profile - it survives a restart and a printer switch.

![The full Desynced-to-Synced flow - 1: the Synced / Desynced toggle; 2: the confirmation dialog naming the diameter to sync to and the stock profile it will switch to; 3: the usual unsaved-changes prompt afterwards, with the custom profile kept intact](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/desynced_to_synced_flow.jpg)

![Feature assignment with mixed mode on](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/features_with_mixed_nozzle.jpg)

With **Synced** on, changing any nozzle syncs all four to the same diameter and switches to the matching stock preset. This is the standard single-diameter workflow. Flipping a custom mixed profile back to Synced never rewrites your profile: the slicer switches to the matching stock profile and names it before you confirm (8.6.3 - earlier versions could overwrite the custom profile with the synced diameters).

FOrcaSlicer also switches to Desynced on load if the printer preset already has differing diameters.

> **Naming note:** this wiki uses **Sparse infill** for the interior lattice, matching the slicing terminology. In the FOrcaSlicer UI, that feature is labeled simply **Infill**.

### Per-nozzle process preset, line width and speed

Each nozzle carries its own process preset (PRP) and prints at its own line width and speed. Set them in the per-nozzle tabs (Nozzle 1 - Nozzle 4 on a U1) on the **Quality** page (line width, first layer line width, plus a per-nozzle **Prime tower line width**) and the **Speed** page. Whichever nozzle a feature is assigned to takes its width and speed from that nozzle's tab. Values typed into the Nozzle 2 - Nozzle 4 tabs take effect immediately; there is no need to reload a preset first. Changing a nozzle's diameter re-picks a matching process preset for that nozzle at once (8.6.4), and entering a diameter in Printer Settings fills in that nozzle's minimum and maximum layer height for you (8.6.3).

Since 8.6 the **first layer line width** is per nozzle too - it used to be one global value applied to every head. And the per-nozzle rows and tabs follow the printer's declared nozzle count with no upper bound: a preset with five or eight toolheads gets five or eight rows, each with its own preset dropdown filtered to that slot's diameter. (Verified in software on 5- and 8-toolhead profiles; only the U1 has been exercised on hardware.)

![Per-nozzle process presets on a five-nozzle profile](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/per_nozzle_preset.png)

Per-nozzle speed settings may turn out to be redundant, since **Other layer speeds** already carries a speed for each feature type. This needs more testing and feedback.

![Per-nozzle process preset, line width and speed settings](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/per_nozzle_settings.jpg)

> **Note:** If all four nozzles are the same size, none of this changes anything - output is identical to a single-diameter slice.

Layer height and initial layer height are the exception - they are a single global setting shown below the nozzle tabs, bounded by the smallest nozzle you actually use. In Desynced mode a note above the Nozzle 1 row reminds you that only Nozzle 1's process preset affects layer height (8.6.4). New objects follow the current **Print Settings -> Multimaterial -> Filament for Features** assignment (Outer walls, Inner walls, Infill, Solid infill). To put a whole object on a single filament instead, there are two ways.

Click **View all object's settings** (next to the **Advanced** toggle); in the **Object/part setting** window, open the **Filament** dropdown and choose one:

![Assigning one filament to an object in the object settings window](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/all_object_settings.jpg)

Or open the **Objects** list, right-click the object, and choose a filament from the **Unify Object Filaments** menu.

![Changing an object's default filament](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/change_default_filament.jpg)

> **Note on naming:** filament and nozzle numbers are used side by side here. On a plain U1 with the default map they are interchangeable - Filament 1 is on Nozzle 1 and so on - which is why the dropdowns above say "filament" while the settings they drive belong to a nozzle. Since 8.6 the two are separate things joined by the [filament to nozzle map](Filament-to-Nozzle-Map): a filament is a material and a color, a nozzle is a diameter in a head, and with a [supply system](Supply-Systems) one nozzle can serve several filaments.

### A note on process presets

FOrcaSlicer now lets each nozzle pick its own process preset (PRP). The line width and speed a nozzle prints at follow from its diameter together with the filament and process presets you choose for it. The built-in bundle now carries 0.2 / 0.6 / 0.8 mm variants for many filaments alongside 0.4 (since 8.5.7-beta.2), but not for all of them - you are free to type in whatever values suit the print, or build your own presets. Keep in mind that layer height and first layer height are clamped by the smallest nozzle in use; if a layer height value triggers an error, use the steps above to move the object off the smallest nozzle.

---

## 6. Slice and Print

When you are ready, click **Slice plate** or **Slice all**. Before the print is released, you are prompted with a **Verify nozzle sizes** button - a technical guardrail. Make sure the listed nozzle sizes match **exactly** how the nozzles are arranged on your printer (see [Before You Print](Before-You-Print) for nozzle replacement). **Only click Verify nozzle sizes if the listed arrangement matches your printer exactly.** Since 8.6.3 a **Verified until restart** checkbox below the Verify button keeps the confirmation for the rest of the session; switching to a different printer profile clears it, because a verification only vouches for *that* profile.

![Slice and verify nozzle sizes](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/slice_and_verify.jpg)

> **Known limitation:** the Verify nozzle sizes button also gates the **Export G-code file** button, but it does **not** gate the **Export G-code...** menu option. That menu path can bypass the guard - but the Snapmaker U1 firmware does not allow mixing nozzle sizes, so you cannot print such a file on the printer anyway.

![Export G-code file button gated by verify](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/export_gcode_gate.jpg)

Once verified, the **Print** button is released. Clicking **Print** takes you to the next screen. If a supply system is configured, the same dropdown also offers **Send to multiACE** - see [Supply Systems](Supply-Systems).

![Print button released](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/print_button.jpg)

If your sliced nozzle arrangement does not match the printer's configuration - for example 0.4 / 0.4 / 0.4 / 0.2 - you get an error.

![Unmatched nozzle arrangement error](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/unmatched_nozzles.jpg)

After switching to the correct arrangement, the nozzles match and you can continue.

![Matched nozzle arrangement](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/matched_nozzles.jpg)

On the next screen you can verify filament assignment. This is the last software safeguard - make sure every selection is correct before sending to print.

![Verify filament assignment and send to print](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/send_to_print.jpg)

Before you print, make sure the hardware matches: see [Before You Print](Before-You-Print) for nozzle selection, hot end replacement, and firmware configuration.

---

## 7. Hiding Online Models on the Home Page

Since 8.6.7, the **Recommended for You** section on the Home page has a **Hide online models** checkbox to the right of its refresh button.

- **Ticked:** FOrcaSlicer stops downloading the recommended model list and its thumbnails, and the section shows a short notice instead. The change is immediate.
- **Unticked:** the models load again right away.

The setting is remembered for the next launch. It affects only that section - **My Devices**, **Recent Files** and signing in work the same either way.

Hiding the models saves the download and makes the Home page quieter. It does not noticeably change memory use or launch time; the Home page itself still loads.

---

## Drag-and-Drop May Not Work Until First Run

On a clean machine that has never had OrcaSlicer installed, dragging an STL onto the FOrcaSlicer window may do nothing. Opening the file from **File -> Import** works normally. Running stock OrcaSlicer once registers the shell handler and might fix drag-and-drop. This is a known installer issue - see [Known Limitations](Known-Limitations).