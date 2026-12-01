# Adjustment Wrench

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Adjustment Wrench"><img src="../../assets/items/adjustment_wrench.png" alt="Adjustment Wrench"></span>Adjustment Wrench</span></div>

The
**Adjustment Wrench** moves wheels relative to their mount and copies complete
mount settings between blocks using **Paper**.

## Modes

Cycle with ++"RMB"++ in the air (sneak to go backwards):

| Mode | Use |
| --- | --- |
| **Adjust** | Shift the wheel of a mount (or the axle of an idler) |
| **Copy** | Save the settings of a block onto an empty Paper |
| **Paste** | Apply settings from a Paper to another block |

## Adjust – wheel offsets

Use the wrench on a **wheel mount**. Which face you click decides the axis; **sneak** to
move in the negative direction.

| Clicked face | Axis | Range | Step |
| --- | --- | --- | --- |
| Wheel face (either wheel face on double mounts) | **Height** | −0.75 – +0.75 blocks | 0.125 |
| Top or bottom face | **Forward / back** | −1.0 – +1.5 blocks | 0.125 |
| Any other side | **Left / right** | −1.0 – +1.5 blocks | 0.125 |

The current offset is shown above the hotbar, e.g. *"Height offset: 0.250 blocks"*.
Offsets work on all Mechanical Drive wheel mounts and on **Offroad's Wheel Mount**.

On an **Idler Wheel Mount**, *Adjust* shifts the idler's axle sideways (±0.25 block in
1/16 steps) to align it with the rest of the track.

## Copy & Paste

1. Hold the wrench in **Copy** mode and an **empty, unnamed Paper** in the **other
   hand**.
2. Use the wrench on the source block. The Paper turns into a settings sheet whose
   tooltip lists every stored value.
3. Switch to **Paste** mode, keep the sheet in the other hand, and use the wrench on the
   target block. Pasting **uses up** the sheet and gives you a blank Paper back.

!!! tip "Pasting onto many blocks"
    Each sheet applies once. Copy onto a **stack** of blank Paper instead of a single
    sheet – the whole stack is written at once, and every paste then uses one sheet from
    it.

| Source block | Paper | Contents |
| --- | --- | --- |
| Wheel mounts | **Mount Settings** | Wheel offsets + suspension tuning |
| Torsion Bar Mounts | **Tank Suspension** | Suspension tuning + spring strength + rest angle |
| Suspension Struts | **Suspension Strut Settings** | Spring dynamics + motion constraint |

![Tank Suspension paper](../assets/images/tank-suspension-paper.webp){ width="380" }

### Messages

| Message | Meaning |
| --- | --- |
| *Hold paper in the other hand* | Copy / Paste need a Paper in the off hand. |
| *This paper is not empty* | Copy only writes onto blank Paper. |
| *Renamed paper cannot store machine settings* | Use an unnamed Paper. |
| *These settings belong to a different machine* | E.g. pasting strut settings onto a wheel mount. |
| *This paper contains no … settings* / *…are invalid* | The sheet is blank or damaged. |

## Recipe

--8<-- "recipes/adjustment_wrench.md"
