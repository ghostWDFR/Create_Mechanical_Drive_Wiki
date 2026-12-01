# Hand Crank

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Hand Crank"><img src="../../assets/items/hand_crank.png" alt="Hand Crank"></span>Hand Crank</span></div>

<div class="cmd-infobox" markdown>

![Hand Crank](../assets/images/hand-crank.webp)

| | |
| --- | --- |
| **Type** | Inline manual generator |
| **Speed** | 32 RPM |
| **Capacity** | 16 SU/RPM → **512 SU** |
| **Connections** | Both ends of its axis |
| **Ponder** | Yes (2 scenes) |

</div>

The Mechanical Drive **Hand Crank** is an **inline** version of Create's hand crank.
Instead of sitting at the end of a line, it is placed *between* two kinetic components
and has a shaft connection on **both** sides of its rotation axis. It is the easiest
way to start an [Engine](engine.md) or a [Stirling Engine](stirling-engine.md) by hand.

## Installation

* Place the crank directly **between two compatible kinetic components** (shafts,
  engines, gearboxes…).
* **Both** sides must be connected. One connected side is not enough.
* Trying to turn the crank without valid connections on both sides **breaks it**.
* A **Create Hand Crank** cannot be used as either neighbouring connection.

## Operation

* Use the crank with an **empty hand** to power the connected network at **32 RPM**.
* **Sneak** while using it to turn in the **opposite direction** (still 32 RPM).
* It provides **16 SU per RPM – 512 SU** at 32 RPM, twice the default capacity of
  Create's Hand Crank.
* It only generates rotation **briefly** after each use – keep cranking to keep the
  network running.

!!! tip
    Placed between two engines, one turn of the crank starts **both** engines at once.

## Recipe

--8<-- "recipes/hand_crank.md"
