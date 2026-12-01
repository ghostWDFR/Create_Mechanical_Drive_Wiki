# Spring Tuning Wrench

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Spring Tuning Wrench"><img src="../../assets/items/spring_tuning_wrench.png" alt="Spring Tuning Wrench"></span>Spring Tuning Wrench</span></div>

The **Spring Tuning Wrench** tunes [Suspension Struts](../connections/suspension-strut.md)
and the torsion bars of [Torsion Bar Mounts](../tracks/running-gear.md#torsion-bar-mount).

## Controls

* ++"RMB"++ in the air – next mode, **sneak** – previous mode.
* ++"RMB"++ on a strut joint or torsion mount – increase, **sneak** – decrease.

## Modes

| Mode | On a Suspension Strut | On a Torsion Bar Mount |
| --- | --- | --- |
| **Spring Strength** | 0.25 – 16 (default 8, step 0.25) | 0.1× – 4× (default 0.65×, step 0.05) |
| **Rest Length** | 1 – 5 blocks (step 0.25) | Rest **angle** −20° – +50° (default +30°, step 5°) |
| **Damping** | 0 – 12 (default 1, step 0.25) | – |
| **Maximum Impulse** | 4 – 256 (default 64, step 4) | – |
| **Alignment Strength** | 0.25 – 16 (default 8, step 0.25) | – |
| **Physics Mode** | Sublevel Alignment / Free Axial Spring / Installation Axis | – |
| **Reset Settings** | Restores defaults (rest length = current length) | Restores defaults |

Modes marked “–” show *"This setting is not available for Drive Wheel Mounts"*.

### Physics modes (struts)

* **Sublevel Alignment** – aligns both attachment frames like an Aeronautics spring.
* **Free Axial Spring** – applies force only along the current strut axis.
* **Installation Axis** – preserves the installed relative pose and allows axial travel.

See [Suspension Strut](../connections/suspension-strut.md) for details.

## Recipe

--8<-- "recipes/spring_tuning_wrench.md"
