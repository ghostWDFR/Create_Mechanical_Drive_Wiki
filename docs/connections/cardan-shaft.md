# Cardan Shaft

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Cardan Shaft"><img src="../../assets/items/cardan_shaft.png" alt="Cardan Shaft"></span>Cardan Shaft</span></div>

<div class="cmd-infobox" markdown>

![Cardan Shaft](../assets/images/cardan-shaft.webp)

| | |
| --- | --- |
| **Ratio** | 1:1 |
| **Length at placement** | 2 – 6 blocks incl. joints |
| **Max bend** | 80° at each end |
| **Elastic pull from** | 4 blocks between centres |
| **Breaks at** | 5.5 blocks / 80° / < 1 block |
| **Ponder** | Yes (4 scenes) |

</div>

A **Cardan Shaft** is an articulated drive shaft with a universal joint at each end. It
connects two kinetic networks even when their shafts do **not line up**, and it keeps
transmitting rotation while the two ends move relative to each other – the classic
propeller shaft between a gearbox and a suspended axle.

## Installing

1. Hold the **Cardan Shaft** and use it on the **first mounting face**. This places the
   first joint and starts a preview.
2. Use it on the **second mounting face** to finish. One item creates **both joints**
   and is consumed only when the connection is completed.
3. Rotation is transferred between the joints **at the same speed**. The articulated
   ends let the shaft work at an angle.

Placement limits:

* The complete shaft **including both joints** must be **2 to 6 blocks** long.
* The bend at either end must not exceed **80°**.
* While only the first point is selected, perform the **Attack** action to cancel.

**Sneak-use a Wrench** on either joint to remove the complete Cardan Shaft and get the
item back.

## Between Sable sublevels

A Cardan Shaft may connect **two different sublevels**, or a sublevel and the world.
Each joint belongs to the body carrying its mounting block.

* As the bodies move, the joints follow and the shaft is rebuilt between their live
  positions while still transmitting rotation.
* Between separate bodies the shaft is also an **elastic constraint**: when the joint
  centres separate beyond **4 blocks**, it starts pulling them together.
* Only enough external force to overpower this pull and reach the breaking geometry can
  tear the connection apart.

## Limits and breakage

| Condition | Result |
| --- | --- |
| Centres approach the breaking distance | The whole shaft gradually **turns red** – reduce the load |
| Centres more than **5.5 blocks** apart | Both joints break, item returned |
| Either end bends past **80°** | Both joints break, item returned |
| Centres forced closer than **1 block** | Both joints break, item returned |
| A joint is removed | The shaft is removed, item returned |

The 5-block centre limit at placement leaves a small safety margin: a completed
cross-sublevel shaft may stretch to 5.5 blocks before it breaks.

## Recipe

--8<-- "recipes/cardan_shaft.md"

Intermediate parts: [Cardan Element and Cardan Yoke](../reference/components.md#cardan-parts).
