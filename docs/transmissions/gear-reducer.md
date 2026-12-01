# Gear Reducer

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Gear Reducer"><img src="../../assets/items/gear_reducer.png" alt="Gear Reducer"></span>Gear Reducer</span></div>

<div class="cmd-infobox" markdown>

![Gear Reducer](../assets/images/gear-reducer.webp)

| | |
| --- | --- |
| **Type** | Selectable ratio gearbox |
| **Ratio** | 1× – 4× |
| **Stress impact** | 2 SU/RPM × ratio |
| **Redstone** | Forces 1× |
| **Ponder** | Yes (2 scenes) |

</div>

The **Gear Reducer** changes rotation speed by a selectable integer ratio. It works in
**both directions**: driven from one side it multiplies speed, driven from the other
it divides it.

## Changing the ratio

* Use the value setting on the reducer to select **1×, 2×, 3× or 4×**. The front of
  the block displays the current ratio.
* Driven from the input side, the output turns *ratio* times faster: 16 RPM at 4×
  becomes 64 RPM.
* Driven from the **output side**, the same ratio works **in reverse**: 32 RPM becomes
  8 RPM at 4×.
* The ratio is **automatically limited** if the result would exceed Create's maximum
  rotation speed.
* Higher ratios create **more stress** (2 SU/RPM × ratio).

## Redstone override

* The selected ratio is remembered until you change it.
* A **redstone signal** forces the reducer to **1×**.
* Remove the signal and the selected ratio returns.

## Recipe

--8<-- "recipes/gear_reducer.md"
