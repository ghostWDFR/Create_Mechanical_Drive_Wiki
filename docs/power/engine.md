# Engine

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Engine"><img src="../../assets/items/engine.png" alt="Engine"></span>Engine</span></div>

<div class="cmd-infobox" markdown>

![Engine](../assets/images/engine.webp)

| | |
| --- | --- |
| **Type** | Kinetic generator |
| **Speed** | 64 RPM |
| **Capacity** | 64 SU/RPM → **4096 SU** |
| **Fuel** | Lava |
| **Tank** | 1000 mB per engine |
| **Consumption** | 20 mB/s (1 engine) |
| **Group size** | up to 3 |
| **Ponder** | Yes (3 scenes) |

</div>

The **Engine** is a lava-burning power source designed for vehicles. It does not start
by itself: fill it with lava, then give it a short external rotation – from a
[Mechanical Starter](mechanical-starter.md), a [Hand Crank](hand-crank.md) or any
other kinetic source. Once running, it holds a steady **64 RPM** until it runs out of
fuel or receives a redstone signal.

## Placement

The engine is a horizontal block with a shaft running through its **front and back**.
When placed next to another engine it automatically turns to line up with it, so
several engines can be chained shaft-to-shaft.

## Fuel

* **Lava bucket** – use it on the engine. One bucket = 1000 mB.
* **Pipes** – the engine accepts lava from Create fluid pipes and pumps on any side.
  Only lava is accepted.
* Each engine stores up to **1000 mB**. Engines in a group share one fuel reserve
  (3 engines → 3000 mB).

A single running engine burns **1 mB per tick (20 mB/s)** – one bucket lasts **50 s**.
For longer trips, carry lava in a [Service Tank](../utilities/service-tank.md) and pump
it into the engines.

!!! tip "Engineer's Goggles"
    With goggles, the engine shows its **fuel** amount and the remaining **burn time**.

## Starting

1. Fill the engine with lava. Fuel alone does **not** start it.
2. Apply a brief external rotation to its shaft.
3. The engine starts and keeps running at **64 RPM**.

The **direction of the starting rotation** becomes the running direction of the
engine. Use the Starter or crank in the other direction to run it in reverse.

While stopped, an engine applies a small stress impact (8 SU/RPM) to the network that
turns it over; once running it adds its full capacity instead.

## Multiple engines

* **Up to three** directly connected engines form one group. A fourth engine in the row
  is ignored.
* Connected engines **share fuel** and start together.
* Every running engine adds **4096 SU** of capacity.
* A Hand Crank placed between two engines starts both from the same line.

| Engines | Capacity | Shared tank | Lava consumption | Full tank lasts |
| --- | --- | --- | --- | --- |
| 1 | 4096 SU | 1000 mB | 20 mB/s | 50 s |
| 2 | 8192 SU | 2000 mB | 40 mB/s | 50 s |
| 3 | 12288 SU | 3000 mB | 80 mB/s | 37.5 s |

!!! note
    Fuel consumption doubles with every additional engine in a group, so three engines
    are powerful but thirsty.

## Redstone

A redstone signal on **any** engine of a group stops the **whole group**. Removing the
signal does **not** restart it – the fuel stays inside, but you need another starter
rotation.

## Display Link

The engine is a **Display Link source** (*Engine Status*). It shows the remaining burn
time and the amount of fuel:

```
T 00:42
F 840
```

On very narrow displays the `T` / `F` prefixes are dropped.

## Recipe

--8<-- "recipes/engine.md"
