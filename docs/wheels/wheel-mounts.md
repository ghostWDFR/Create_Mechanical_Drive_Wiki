# Wheel Mounts

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Steering Wheel Mount"><img src="../../assets/items/steering_wheel_mount.png" alt="Steering Wheel Mount"></span>Steering Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Rigid Wheel Mount"><img src="../../assets/items/rigid_wheel_mount.png" alt="Rigid Wheel Mount"></span>Rigid Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Rigid Steering Wheel Mount"><img src="../../assets/items/rigid_steering_wheel_mount.png" alt="Rigid Steering Wheel Mount"></span>Rigid Steering Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Double Wheel Mount"><img src="../../assets/items/double_wheel_mount.png" alt="Double Wheel Mount"></span>Double Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Double Steering Wheel Mount"><img src="../../assets/items/double_steering_wheel_mount.png" alt="Double Steering Wheel Mount"></span>Double Steering Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Double Rigid Wheel Mount"><img src="../../assets/items/double_rigid_wheel_mount.png" alt="Double Rigid Wheel Mount"></span>Double Rigid Wheel Mount</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Double Rigid Steering Wheel Mount"><img src="../../assets/items/double_rigid_steering_wheel_mount.png" alt="Double Rigid Steering Wheel Mount"></span>Double Rigid Steering Wheel Mount</span></div>

![All seven wheel mounts](../assets/images/wheel-mounts.webp){ .cmd-shot }

![All wheel mounts](../assets/images/banner-wheel-mounts.webp){ .cmd-shot }

A wheel mount holds a tire, drives it from a shaft and – depending on the variant –
suspends and steers it. All mounts are kinetic blocks and work with Create shafts.

## Overview

| Mount | Wheels | Suspension | Steering | Drive shaft |
| --- | --- | --- | --- | --- |
| **Steering Wheel Mount** | 1 | Spring | Yes | Back side |
| **Rigid Steering Wheel Mount** | 1 | Rigid contact | Yes | Back side |
| **Rigid Wheel Mount** | 1 | Rigid contact | No | Back side |
| **Double Steering Wheel Mount** | 2 | Independent springs | Yes | One input, both wheels |
| **Double Wheel Mount** | 2 | Independent springs | No | Continuous, through the block |
| **Double Rigid Steering Wheel Mount** | 2 | Rigid contact | Yes | One input, both wheels |
| **Double Rigid Wheel Mount** | 2 | Rigid contact | No | Continuous, through the block |

* **Suspended** mounts follow the terrain with a spring and damper. Use them for
  anything that should drive smoothly over bumps.
* **Rigid** mounts keep the wheel at a fixed height with *rigid contact* – no suspension
  travel. Good for slow utility machines, trailers or very heavy vehicles.

## Placement

* The **wheel face** of a mount points **towards you** when you place it.
* If a shaft is already next to the spot, the mount turns its drive side towards that
  shaft automatically.
* **Sneak** while placing to reverse the orientation.

## Tires

* Use a **tire** on the **wheel face** (or the bottom face) to install it.
* Use an **empty hand** on the same face to remove it.
* Double mounts have a wheel face on **each side** – each side is equipped separately.
* Mechanical Drive mounts accept Offroad tires as well as the
  [Mechanical Drive tires](tires.md).

## Driving

Rotation on the **drive shaft** turns the installed wheel(s).

* **Single mounts**: the drive shaft enters from the **back** (the side opposite the
  wheel).
* **Double Wheel Mount / Double Rigid Wheel Mount**: the drive shaft runs **through**
  the block. Either end can be driven, and the rotation is also passed on to the next
  block – you can chain several axles on one shaft.

## Steering

Steering mounts have a **steering shaft** on the two sides perpendicular to the wheel.

* Rotating the steering shaft **turns the wheel**. The shaft's rotation accumulates into
  a target angle; the wheel follows it.
* Maximum wheel angle is **45°** either way.
* The **shaft speed** controls how quickly the wheel reaches the target – the wheel
  moves at 8–64 RPM, faster when it is far from the target.
* Steering rotation is **passed through** the mount: continue the steering shaft out of
  the other side to the next mount and all of them steer together.

### Steering Input Angle

A value setting on every steering mount (*Steering Input Angle*, shown as *Left* /
*Right*). It sets **how many degrees of steering-shaft rotation** correspond to the full
45° wheel lock.

| Setting | Range | Default |
| --- | --- | --- |
| Steering Input Angle | 5° – 360° (5° steps) | 90° |

Small values make the steering quick and twitchy; large values make it slow and precise.

## Suspension Strength

Suspended mounts have a **Suspension Strength** value setting.

| Setting | Range | Default |
| --- | --- | --- |
| Suspension Strength | 5 – 180 | 10 |

Raise it for heavy vehicles that sink too much, lower it for a softer ride. For finer
control use the [Screwdriver](../tools/screwdriver.md).

## Fine-tuning

| Tool | What it adjusts |
| --- | --- |
| [Screwdriver](../tools/screwdriver.md) | Spring, damping, bump clearance / force, max impulse, drive force, grip |
| [Adjustment Wrench](../tools/adjustment-wrench.md) | Wheel offset – height, forward/back, left/right; copy & paste of all mount settings |
| [Shaft Rotation Indicator](../utilities/shaft-rotation-indicator.md) | Installed instead of a tire: previews wheel rotation without ground contact |

Both tools also work on **Offroad's own Wheel Mount**.

## Recipes

=== "Steering Wheel Mount"

    --8<-- "recipes/steering_wheel_mount.md"

=== "Rigid Steering"

    --8<-- "recipes/rigid_steering_wheel_mount.md"

=== "Rigid"

    --8<-- "recipes/rigid_wheel_mount.md"

=== "Double Steering"

    --8<-- "recipes/double_steering_wheel_mount.md"

=== "Double"

    --8<-- "recipes/double_wheel_mount.md"

=== "Double Rigid Steering"

    --8<-- "recipes/double_rigid_steering_wheel_mount.md"

=== "Double Rigid"

    --8<-- "recipes/double_rigid_wheel_mount.md"
