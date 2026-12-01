# Mounts and Wheels

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Sprocket Mount"><img src="../../assets/items/sprocket_mount.png" alt="Sprocket Mount"></span>Sprocket Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Idler Wheel Mount"><img src="../../assets/items/idler_mount.png" alt="Idler Wheel Mount"></span>Idler Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Torsion Bar Mount"><img src="../../assets/items/torsion_mount.png" alt="Torsion Bar Mount"></span>Torsion Bar Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Long Torsion Bar Mount"><img src="../../assets/items/long_torsion_mount.png" alt="Long Torsion Bar Mount"></span>Long Torsion Bar Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Sprocket Wheel"><img src="../../assets/items/sprocket_wheel.png" alt="Sprocket Wheel"></span>Sprocket Wheel</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Idler Wheel"><img src="../../assets/items/idler_wheel.png" alt="Idler Wheel"></span>Idler Wheel</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Road Wheel"><img src="../../assets/items/drive_wheel.png" alt="Road Wheel"></span>Road Wheel</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Large Road Wheel"><img src="../../assets/items/drive_wheel_big.png" alt="Large Road Wheel"></span>Large Road Wheel</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Support Roller"><img src="../../assets/items/support_wheel.png" alt="Support Roller"></span>Support Roller</span></div>

Tracked running gear is built from **mounts** (blocks) and **wheels** (items installed
into the mounts). Every mount faces sideways; its **front face** is where the wheel
sits. Use a wheel item on that face to install it and an **empty hand** to take it out
again.

![Sprocket and idler on a hull](../assets/images/track-sprocket-idler.webp){ .cmd-shot }

## Mounts

### Sprocket Mount

The **driven** end of a track.

* A kinetic block – connect it to a shaft (usually a
  [Tank Transmission](../transmissions/tank-transmission.md) output).
* Holds a **[Sprocket Wheel](#sprocket-wheel)**, which drives the whole track.
* Every track **starts and ends** at a sprocket; one sprocket carries one track.
* With an empty hand on the front face of a sprocket that carries a track, the **track is
  taken apart** and its links are returned.
* With a [Shaft Rotation Indicator](../utilities/shaft-rotation-indicator.md) installed
  instead of a wheel it shows the direction of rotation.

### Idler Wheel Mount

The **non-driven** return wheel at the other end.

* Holds an **[Idler Wheel](#idler-wheel)** (or a Shaft Rotation Indicator) without
  connecting it to a kinetic network.
* The axle can be shifted sideways with the
  [Adjustment Wrench](../tools/adjustment-wrench.md) in *Adjust* mode – up to
  ±4/16 block in 1/16 steps – to line the idler up with the rest of the track.

### Torsion Bar Mount

![Torsion bar mounts](../assets/images/torsion-mounts.webp){ .cmd-shot }

A compact **suspension mount** for road wheels.

* Holds a **[Road Wheel](#road-wheels)** on a swinging arm (½ block long) that **follows
  the terrain** and cushions the vehicle.
* Has a second slot on top for a **[Support Roller](#support-roller)**.
* **Wrench** it to **flip** the arm to the other side.
* Tunable with the [Spring Tuning Wrench](../tools/spring-tuning-wrench.md) and the
  [Screwdriver](../tools/screwdriver.md) – see [Tuning](tuning.md).

### Long Torsion Bar Mount

![Long torsion bar mounts](../assets/images/long-torsion-mounts.webp){ .cmd-shot }

A long-arm version for **large running gear**.

* Holds a **[Large Road Wheel](#road-wheels)**.
* The arm is **twice as long** (1 block), so the wheel travels further.
* Wrench it to flip the arm, exactly like the regular Torsion Bar Mount.

!!! info "Suspension only on a sublevel"
    Torsion mounts push against the ground only when the vehicle is a Sable sublevel.

## Wheels

| Wheel | Fits into | Role |
| --- | --- | --- |
| **Sprocket Wheel** | Sprocket Mount | Toothed wheel that drives the track |
| **Idler Wheel** | Idler Wheel Mount | Return wheel at the non-driven end |
| **Road Wheel** | Torsion Bar Mount | Suspended wheel carrying the weight |
| **Large Road Wheel** | Long Torsion Bar Mount | Larger suspended wheel |
| **Support Roller** | Top slot of a Torsion Bar Mount | Holds up the upper run of the track |

### Sprocket Wheel

Installed into a Sprocket Mount. It is the first and last wheel of every track.

### Idler Wheel

Installed into an Idler Wheel Mount.

### Road Wheels

A **Road Wheel** goes into a Torsion Bar Mount, a **Large Road Wheel** into a Long
Torsion Bar Mount. A track needs **at least one** suspended road wheel.

### Support Roller

Installed on **top** of a Torsion Bar Mount. If the track passes too low above the mount
you get *"The track runs too low for a support roller here."* – raise the track or use
another mount.

## Recipes

=== "Sprocket Mount"

    --8<-- "recipes/sprocket_mount.md"

=== "Idler Mount"

    --8<-- "recipes/idler_mount.md"

=== "Torsion Bar Mount"

    --8<-- "recipes/torsion_mount.md"

=== "Long Torsion Bar Mount"

    --8<-- "recipes/long_torsion_mount.md"

=== "Wheels"

    --8<-- "recipes/sprocket_wheel.md"

    --8<-- "recipes/idler_wheel.md"

    --8<-- "recipes/drive_wheel.md"

    --8<-- "recipes/drive_wheel_big.md"

    --8<-- "recipes/support_wheel.md"

The wheel discs, torsion bars and mount components are listed under
[Crafting Components](../reference/components.md).
