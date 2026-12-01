# Drive Chain

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Chain Gear"><img src="../../assets/items/chain_gear.png" alt="Chain Gear"></span>Chain Gear</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Drive Chain"><img src="../../assets/items/chain_linkage.png" alt="Drive Chain"></span>Drive Chain</span></div>

<div class="cmd-infobox" markdown>

![Drive Chain](../assets/images/drive-chain.webp)

| | |
| --- | --- |
| **Parts** | Chain Gear (block), Drive Chain (item) |
| **Ratio** | 1:1 between all gears |
| **Gears per loop** | 2 – 64 |
| **Loop size** | within 10 blocks |
| **Chain cost** | ≈ 0.4 Drive Chain per block of chain |
| **Ponder** | Yes (3 scenes) |

</div>

A **Drive Chain** links several **Chain Gears** into one loop so that they all turn at
the **same speed**. Chains are the most flexible way to move power across a vehicle –
and with Sable they can even connect two separately moving bodies.

## Chain Gears

**Chain Gears** are kinetic shafts with a sprocket. Place them with the **same rotation
axis** before linking them.

!!! note "Obtaining Chain Gears"
    In version 1.0.0 the Chain Gear has no crafting recipe of its own – take it from the
    creative tab. Check JEI/EMI in your pack in case a recipe has been added.

## Linking a chain

1. Hold a **Drive Chain** and use it on each Chain Gear **in order** around the loop.
2. Use the **first** selected gear again to close the loop.
3. The required number of Drive Chains is consumed from your hand and stored in the
   gears.

A completed chain transmits rotation between **all** linked gears at the same speed.
Sneak-use or put the chain away to cancel a selection.

### Rules

* All gears must lie in **one plane** and use **matching axes**.
* The loop must fit within **10 blocks**.
* The chain must follow the **outer edge** of the gears and may **not cross itself**.
* A gear can only belong to **one** chain.
* Between 2 and 64 gears per loop.

### Straight links

Two Chain Gears form a **straight** chain link. Any matching Chain Gear placed **on the
same straight span** – between the endpoints, in the same plane and with the same axis
– joins the driven line without creating a new loop. Only the two end gears store the
chain.

## Chains between Sable sublevels

![Chain on a sublevel](../assets/images/banner-sublevels.webp){ .cmd-shot }

* A **two-gear** chain may connect one moving sublevel to another, or a sublevel to the
  normal world.
* The two sublevels must keep the **same orientation** (they may differ by up to about
  20°).
* The flexible link follows small movements between the two bodies instead of requiring
  a rigid loop.
* **Larger loops** (three or more gears) must stay on **one** sublevel.
* If either side rotates away, shifts too far out of plane or stretches the chain too
  much, the link **breaks** and **refunds** its Drive Chains.

## Breaking

Breaking any linked Chain Gear removes the **whole chain** and returns the stored Drive
Chains.

## Recipe

--8<-- "recipes/chain_linkage.md"
