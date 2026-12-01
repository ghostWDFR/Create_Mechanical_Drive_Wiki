# Stirling Engine

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Stirling Engine Core"><img src="../../assets/items/stirling_engine_core.png" alt="Stirling Engine Core"></span>Stirling Engine Core</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Stirling Engine Heater"><img src="../../assets/items/stirling_engine_heater.png" alt="Stirling Engine Heater"></span>Stirling Engine Heater</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Stirling Heater Cover"><img src="../../assets/items/stirling_engine_heater_cover.png" alt="Stirling Heater Cover"></span>Stirling Heater Cover</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Stirling Engine Output"><img src="../../assets/items/stirling_engine_output.png" alt="Stirling Engine Output"></span>Stirling Engine Output</span></div>

<div class="cmd-infobox" markdown>

![Stirling Engine](../assets/images/stirling-engine.webp)

| | |
| --- | --- |
| **Type** | Multiblock kinetic generator |
| **Blocks** | Heater, Core, Output |
| **Speed** | up to 256 RPM |
| **Capacity** | 256 SU (+512 SU per Flywheel) |
| **Heat source** | Blaze Burner, Kindled or hotter |
| **Time to full heat** | 10 min |
| **Overheat** | at 100 % stored heat |
| **Ponder** | Yes (7 scenes) |

</div>

The **Stirling Engine** turns stored heat into fast rotation. It is built from three
blocks in a line and drives a crankshaft through a visible piston and linkage. It is
much faster than the [Engine](engine.md) but needs careful **heat management** –
leave it on a Blaze Burner for too long and it overheats.

## Assembly

1. Place the **Stirling Engine Heater**. It is the hot end of the engine.
2. Place the **Stirling Engine Core** directly against the Heater, **facing the same way**.
3. Finish with the **Stirling Engine Output**. Its front must point **away** from the Core.
4. All three blocks must share one direction and touch each other.
5. Leave **one empty block** after the Output and place a **shaft across** the engine –
   this is the crankshaft.
6. Optionally mount one or more [Flywheels](flywheel.md) on the same shaft.

### Crankshaft orientation

* The crankshaft may lie **horizontally across** the engine or stand **vertically** –
  it must be **perpendicular** to the three engine blocks.
* A shaft pointing *along* the engine cannot connect to the piston.
* The piston and linkage rotate automatically into the plane of the chosen shaft.

## Heating and starting

1. Put a **Blaze Burner** against the outside of the Heater. It must be **Kindled or
   hotter** (fed with fuel).
2. Heat builds up gradually. Engineer's Goggles show the stored heat and the heat
   source.
3. Give the warm engine a short external turn, e.g. with a [Hand Crank](hand-crank.md)
   or a [Mechanical Starter](mechanical-starter.md).
4. The **direction of that first turn** becomes the running direction.
5. While heated, the Output drives the crankshaft at up to **256 RPM** with
   **256 SU** of capacity.

A **redstone signal on the Core** stops the engine without removing its stored heat.

## Heat management

The Heater keeps storing heat for as long as the heat source is active.

| Stored heat | Effect |
| --- | --- |
| below 70 % | Full speed (256 RPM) |
| 70 % – 100 % | Speed drops in visible steps of 12.5 % |
| 100 % | **Overheated** – the engine stops |

To recover from an overheat, remove the heat source and wait until the stored heat
falls. Cooling happens automatically whenever the Heater is not receiving heat and is
twice as fast as heating.

### Heater Cover

The **Stirling Heater Cover** is a quick way to cool the engine without removing the
Blaze Burner:

* Use the Cover on the Heater to install it. While covered, the Heater **stops accepting
  heat** and begins cooling.
* Use the covered Heater with an **empty hand** to remove the Cover.

### Handling a hot Heater

The Heater **keeps its stored heat** when broken and carried as an item.

* At **70 % heat or above**, carrying it in a survival inventory hurts you once per
  second.
* It slowly cools down in the inventory.
* **Drop it into water** to cool it about 20 times faster.
* Once cooled, it can be picked up safely.

## Goggle information

| Block | Shows |
| --- | --- |
| Heater | Heat source, *Receiving heat* / *No heat*, *Covered*, current heat, *Overheated* |
| Core / Output | *Heat stable* / *Waiting for heat*, output speed |

## Recipes

All Stirling parts are made in a **Mechanical Crafter**.

=== "Heater"

    --8<-- "recipes/stirling_engine_heater.md"

=== "Core"

    --8<-- "recipes/stirling_engine_core.md"

=== "Output"

    --8<-- "recipes/stirling_engine_output.md"

=== "Heater Cover"

    --8<-- "recipes/stirling_engine_heater_cover.md"
