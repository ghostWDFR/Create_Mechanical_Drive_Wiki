# Dog Clutch

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Dog Clutch"><img src="../../assets/items/dog_clutch.png" alt="Dog Clutch"></span>Dog Clutch</span></div>

<div class="cmd-infobox" markdown>

![Dog Clutch](../assets/images/dog-clutch.webp)

| | |
| --- | --- |
| **Type** | Redstone-controlled branch clutch |
| **Default** | Engaged |
| **Redstone** | Disengages |
| **Ponder** | Yes |

</div>

The **Dog Clutch** sits on a through-shaft and has a **sliding gear** that meshes with a
neighbouring cogwheel. It lets you switch a **side branch** on and off without stopping
the main drivetrain.

## Behaviour

* **No redstone signal** → the clutch is **engaged**. Its sliding gear meshes with the
  neighbouring cogwheel and transfers rotation into the side branch.
* **Redstone signal** → the clutch **disengages** and moves its gear away from the
  cogwheel.
* The shaft **through** the Dog Clutch **keeps rotating** in both states – only the side
  connection is broken.

## Typical uses

* Run a secondary machine (pump, winch, drill…) **only when needed** while the engine
  keeps driving the vehicle.
* **Select a branch**: several Dog Clutches on a common drivetrain decide which branch
  receives power. Switching the clutch states moves power from one branch to another
  while the main shaft keeps running.

## Recipe

--8<-- "recipes/dog_clutch.md"
