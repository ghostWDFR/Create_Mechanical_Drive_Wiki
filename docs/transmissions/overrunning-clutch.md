# Overrunning Clutch

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Overrunning Clutch"><img src="../../assets/items/overrunning_clutch.png" alt="Overrunning Clutch"></span>Overrunning Clutch</span></div>

<div class="cmd-infobox" markdown>

![Overrunning Clutch](../assets/images/overrunning-clutch.webp)

| | |
| --- | --- |
| **Type** | Inline one-way clutch (freewheel) |
| **Setting** | Allowed Rotation: CW / CCW |
| **Redstone** | Locks – transmits both ways |
| **Ponder** | Yes |

</div>

The **Overrunning Clutch** is a freewheel: it passes rotation in **one direction only**.
Use it anywhere a mechanism should be driven forward but allowed to coast or overrun
backward.

## Placement

* Place it **inline** on a shaft so the shaft line passes through both ends.
* When possible it aligns itself to neighbouring shaft connections.

## Behaviour

* When the input turns in the **allowed direction**, the clutch engages and drives the
  output.
* **Reverse rotation is not transmitted** – the input side spins while the output side
  stays still.
* The **Allowed Rotation** value setting on the side chooses which direction passes
  (*Clockwise* or *Counter-clockwise*).
* A **redstone signal locks** the clutch: it then transmits rotation in **both**
  directions like a normal shaft.

## Recipe

--8<-- "recipes/overrunning_clutch.md"
