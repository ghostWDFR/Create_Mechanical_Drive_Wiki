# Service Tank

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Service Tank"><img src="../../assets/items/service_tank.png" alt="Service Tank"></span>Service Tank</span></div>

<div class="cmd-infobox" markdown>

![Service Tanks](../assets/images/service-tank.webp)

| | |
| --- | --- |
| **Type** | Fluid storage |
| **Base capacity** | 6000 mB (6 buckets) |
| **Linked tanks** | up to 2 adjacent Fluid Tanks |
| **Capacity with 2 tanks** | 6000 + 2 × Create tank capacity |
| **Pipes** | All sides |

</div>

The **Service Tank** is a compact, horizontally oriented fluid tank for vehicles – ideal
for carrying **lava for the [Engine](../power/engine.md)**, water or any other fluid. On
its own it holds **6000 mB**, and it can absorb neighbouring Create **Fluid Tanks** to
grow without becoming a big multiblock.

## Basics

* Placed facing the player, rotatable with a wrench.
* Fill or empty it with **buckets** or with Create **pipes and pumps** on any side.
* It behaves like a Create Fluid Tank: Engineer's Goggles show its content.

## Linking Fluid Tanks

Place a **single-block Create Fluid Tank** (1×1×1) directly next to the Service Tank and
it is **absorbed**:

* Up to **two** adjacent Fluid Tanks can be linked.
* Each linked tank adds one Fluid Tank's capacity (8000 mB with Create's default config).
* Linked tanks **keep a single-block look** and do not merge with other Fluid Tanks.
* The fluid inside a tank being linked is moved into the Service Tank – it must be the
  **same fluid** (or one of them empty).
* Only plain 1×1×1 Fluid Tanks can be linked – not multiblock tanks.

| Linked tanks | Capacity (default config) |
| --- | --- |
| 0 | 6000 mB |
| 1 | 14000 mB |
| 2 | 22000 mB |

When a linked tank is broken or the Service Tank is removed, fluid that no longer fits
is moved back into the detached tanks.

!!! example "Engine fuel"
    One Engine burns 1000 mB of lava in 50 s. A Service Tank with two linked Fluid Tanks
    carries 22 buckets – about 18 minutes for a single engine. Pump the lava from the
    tank into the engine with Create pipes.

## Recipe

--8<-- "recipes/service_tank.md"
