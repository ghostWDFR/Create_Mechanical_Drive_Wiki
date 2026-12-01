# Flywheel

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Flywheel"><img src="../../assets/items/stirling_engine_flywheel.png" alt="Flywheel"></span>Flywheel</span></div>

<div class="cmd-infobox" markdown>

![Flywheel](../assets/images/flywheel.webp)

| | |
| --- | --- |
| **Type** | Inline shaft component |
| **Works from** | 64 RPM |
| **Bonus** | +512 SU each |
| **Effective count** | up to 4 per shaft |
| **Excess cost** | 256 SU each |
| **Ponder** | Yes (2 scenes) |

</div>

The **Flywheel** is a heavy rotating mass that can be installed directly into **any
rotating shaft line**. On a fast shaft it adds stress capacity to the network – a
great companion for the [Stirling Engine](stirling-engine.md).

## How it works

* **Below 64 RPM** the Flywheel is still building momentum and provides **no bonus**.
* **At 64 RPM or faster**, each effective Flywheel adds **512 SU** of stress capacity.
* Up to **four** Flywheels on the same shaft provide the full benefit (+2048 SU).
* Every **additional** Flywheel on that shaft adds nothing and **consumes 256 SU**
  instead.

The Flywheel spins up and coasts down smoothly, so its visual speed lags behind the
shaft for a moment after starting or stopping.

## Flywheels from other mods

Since version 1.1.0, **Create's own Flywheel** also gives the bonus – but only on the
crankshaft of a [Stirling Engine](stirling-engine.md). There it works exactly like the
Flywheel above: the same 64 RPM threshold, spin-up time, +512 SU bonus and limit of
four per shaft, and both kinds can be mixed on one shaft. On any other shaft Create's
Flywheel behaves as it does without this mod.

Flywheels from other mods can be added with a datapack: put their block ids into the
block tag `mechanical_drive:flywheels`.

## Recipe

--8<-- "recipes/stirling_engine_flywheel.md"
