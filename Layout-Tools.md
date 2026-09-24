# Layout Tools

**New in v2.3.2-fos.8.6.6.** Three right-click tools for arranging several objects at once in **Prepare**: **Align to First**, **Distribute First to Last**, and **Nest**. Select the objects, right-click one of them - in the 3D view or in the object list - and pick the tool. Each one is a single undo step.

---

## Selection Order Matters

Align and Distribute are built around *which object you selected first* (and, for Distribute, last). Select with **Ctrl-click**, in the 3D view or the object list, and the order of your clicks is remembered.

A box selection has no click order. In that case the order is the order the objects appear in the object list.

---

## Align to First

Select **two or more** objects, right-click, **Align to First** > **Top**, **Left**, **Bottom** or **Right**.

The **first object you selected stays where it is.** Every other selected object moves so that its matching edge lines up with the first object's edge.

- **Top** is the back of the plate (+Y) and **Bottom** the front, as seen from the top view.
- Objects only move in X and Y. Nothing rotates, and nothing moves up or down.
- Each object is treated as its whole footprint. Modifiers do not count toward its size.

**Align to First > Left.** The red cube, marked *1st*, was selected first:

![Before Align to First > Left: seven cubes scattered, the first-selected red cube marked 1st, the Align to First submenu open](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/align_left_before.png)

![After: every cube's left edge on the red cube's left edge, forming one column](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/align_left_after.png)

**Align to First > Top**, same cubes and the same first object:

![Before Align to First > Top: the same seven cubes, red cube marked 1st](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/align_top_before.png)

![After: every cube's back edge on the red cube's back edge, forming one row](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/align_top_after.png)

> **Align does not check for collisions.** It moves objects along one direction only, so objects that end up in the same row or column can overlap, as in the Top example above. Check the result, or use [Nest](#nest) when objects must not touch.

---

## Distribute First to Last

Select **three or more** objects, right-click, **Distribute First to Last**, and pick one of eight options:

| Option | What becomes even |
|---|---|
| **Distribute left** / **right** | the spacing of the objects' left / right edges |
| **Distribute horizontal center** | the spacing of their centers, left to right |
| **Distribute horizontal spacing** | the gaps between neighbouring objects, left to right |
| **Distribute top** / **bottom** | the spacing of their back / front edges |
| **Distribute vertical center** | the spacing of their centers, front to back |
| **Distribute vertical spacing** | the gaps between neighbouring objects, front to back |

The **first and last objects you selected stay in place** and set the two ends. The objects in between keep their current order along that direction and are spaced evenly between the two ends. It works in either direction - the first object may be to the right of, or behind, the last.

**Distribute left.** The red cube (*1st*) and the teal cube (*Last*) set the two ends:

![Before Distribute left: seven cubes, red marked 1st and teal marked Last, the Distribute First to Last submenu open](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/distribute_left_before.png)

![After: the left edges of the cubes between red and teal are evenly spaced; red and teal have not moved](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/distribute_left_after.png)

**Distribute vertical spacing**, same cubes and the same two ends:

![Before Distribute vertical spacing: red marked 1st at the back, teal marked Last at the front](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/distribute_vertical_before.png)

![After: equal front-to-back gaps between neighbours, red and teal unmoved](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/distribute_vertical_after.png)

> **Distribute does not check for collisions either.** If the objects together are deeper (or wider) than the space between the two ends, the equal gap becomes negative and neighbours overlap - as the tan and blue cubes do above. Pick two ends further apart, or use [Nest](#nest).

---

## Nest

Select the objects, right-click, **Nest** > **Close (2mm gap)** or **Loose (3.5mm gap)**.

Nest packs the selected objects onto the plate as densely as it can. It moves them in X and Y and turns them in 90-degree steps.

- **The plate** is the one the first selected object is on, or the current plate if that object is off every plate.
- **Objects you did not select** stay exactly where they are, and the selection is packed around them. Objects on other plates are not touched.
- **Anything that does not fit** goes to a new plate.
- **Close or Loose** is the gap between objects. Loose matches the 3.5 mm the slicer prefers between objects; Close packs tighter.
- **The plate edge:** objects are kept at least 3.5 mm from it, so the spiral-lift boundary warning does not appear.

### A worked example

48 objects - a C-shaped arch, a large block, six colored cubes and a batch of small tan cubes - many of them off the plate. The arch's **Brim type** is **Auto**.

![Before Nest: 48 objects, many off the plate, the Nest submenu open with Close (2mm gap) and Loose (3.5mm gap)](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/nest_before_brim.png)

**1. Nest > Close (2mm gap), arch on Auto brim.** Orca's auto-brim rule gives the tall thin arch a wide brim, and Nest keeps room for it - the gap around the arch is its brim. Not everything fits, and the rest is left off the plate.

![After Nest with the arch on Auto brim: wide clearance around the arch for its brim, some cubes still off the plate](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/nest_after_brim.png)

**2. Arch set to No-brim, Nest again.** The arch prints fine without a brim, so its brim type is set to **No-brim**. Everything now fits, including cubes inside the arch's pocket.

![After Nest with the arch on No-brim: all objects on the plate, cubes packed inside the C shape](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/nest_after_without_brim.png)

**3. Prime tower added after nesting.** Switching to a Synced four-head setup with more filaments adds a prime tower. The tower did not exist when Nest ran, so it lands on top of cubes, and slicing warns of a conflict between the wipe tower and a cube.

![Sliced after adding the prime tower: the tower overlaps cubes at the back left, and a G-code conflict warning names WipeTower and Cube](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/nest_then_tower_and_slice.png)

**4. Nest again, now that the tower exists** - with tree support also enabled. Nest packs around the tower and leaves room for the support.

![After Nest again: the prime tower at the back left has its own space, objects packed around it](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/layout_tools/nest_then_tower_and_slice_then_nest_again.png)

> **Order that works best:** set up filaments, the prime tower and support first, slice once, then Nest. Nest can only keep clear of a tower that exists and a support footprint it has seen.

### Real outlines, not boxes

Nest uses each object's real outline as seen from above, not a box around it. The pocket of a C or U shape can take other objects, and two C shapes can nest into each other.

### Support and brim are counted

Support and brim take up plate space too, and tree support in particular often spreads well past the model at its base. Nest leaves room for them:

- **After a slice,** Nest uses the actual support and brim from that slice, object by object. This is exact.
- **Before a slice, or after changing a setting,** Nest estimates them from the model and your settings, and a notification says so. **Slice, then Nest again** for an exact fit.
- **An object with no overhangs gets no room for support,** so plain blocks pack as tightly with support enabled as without.
- **Brim follows Orca's own auto-brim rule.** It is based on how likely a part is to tip over, not on overhangs, so a tall thin part can get a brim it does not need. If a part prints fine without one, set that object's **Brim type** to **No-brim**, and Nest follows it.

### How good is the packing?

Nest tries many packing orders within a few seconds and keeps the best one. It places objects one at a time and does not go back to rearrange earlier ones, so on a very full plate a person can sometimes still fit one more by hand.

In **By object** print sequence, Nest keeps the full print-head clearance between objects, whichever gap you picked.

---

See also: [Known Limitations](Known-Limitations), [Release Notes](Release-Notes).
