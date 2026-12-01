# Worm Gears

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Worm Gear"><img src="../../assets/items/worm_gear_regular.png" alt="Worm Gear"></span>Worm Gear</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Small Worm Gear"><img src="../../assets/items/worm_gear_small.png" alt="Small Worm Gear"></span>Small Worm Gear</span></div>

<div class="cmd-infobox" markdown>

![Worm Gear](../assets/images/worm-gear.webp)

| | Worm Gear | Small Worm Gear |
| --- | --- | --- |
| **Meshes with** | Cogwheel | Large Cogwheel |
| **Ratio** | 1:4 | 1:8 |
| **Stage 1 capacity** | ×4 | ×8 |
| **Back-driving** | No | No |
| **Ponder** | 3 scenes | 3 scenes |

</div>

**Worm Gears** are one-way, 90° reduction gears. A rotating worm drives a Create
cogwheel next to it at a fixed, strongly reduced speed – and in exchange multiplies the
**stress capacity** that is passed on. The worm cannot be driven back by the cogwheel.

There are two sizes:

* **Worm Gear** – meshes only with Create's regular **Cogwheel**, ratio **1:4**.
* **Small Worm Gear** – meshes only with Create's **Large Cogwheel**, ratio **1:8**.

## Setting up a mesh

* Place the worm beside a supported cogwheel (or a compatible shaft) – it **aligns itself
  automatically**.
* For a valid mesh, the **worm axis**, the **cogwheel axis** and the **direction between
  them** must all be **different axes**.
* Feed rotation into **either end** of the worm's shaft axis.
* The output continues from the cogwheel into another kinetic network, redirected by
  90°.

| Worm | Input | Cogwheel output |
| --- | --- | --- |
| Worm Gear | 64 RPM | 16 RPM |
| Small Worm Gear | 64 RPM | 8 RPM |

## Chaining worms

Worm Gears **of the same type** placed directly beside each other along the same rotation
axis join seamlessly into **one continuous worm shaft** and share rotation through it.
Each cogwheel driven along that shaft is a further *stage*, and the stress capacity
multiplier falls with every stage:

| Stage | Worm Gear | Small Worm Gear |
| --- | --- | --- |
| 1st | ×4 | ×8 |
| 2nd | ×2 | ×4 |
| 3rd | ×1.5 | ×2 |
| 4th and later | ×1 | ×1 |

## One-way behaviour

* The worm drives the cogwheel, but the **cogwheel cannot drive the worm**.
* If the cogwheel is powered by another kinetic source, it becomes **back-driven**. That
  rotation is **not** transferred into the worm, and the back-driven cogwheel applies
  effectively **unlimited stress** to its own network.
* If the back-driving network has **more than 1024 SU** of capacity, the **cogwheel is
  destroyed**.

## Encased variant

Use **Andesite Casing** on a worm to turn it into an **encased** variant. It keeps
transmitting rotation, but no longer forms seamless worm-shaft extensions with its
neighbours.

## Recipes

=== "Worm Gear"

    --8<-- "recipes/worm_gear_regular.md"

=== "Small Worm Gear"

    --8<-- "recipes/worm_gear_small.md"
