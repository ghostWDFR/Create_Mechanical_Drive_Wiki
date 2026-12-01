# Rotary Limiter

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Rotary Limiter"><img src="../../assets/items/rotary_limiter.png" alt="Rotary Limiter"></span>Rotary Limiter</span></div>

<div class="cmd-infobox" markdown>

![Rotary Limiter](../assets/images/rotary-limiter.webp)

| | |
| --- | --- |
| **Type** | Angle-limited output |
| **Maximum Angle** | 5° – 360° (5° steps) |
| **Default** | 45° |
| **Output speed** | max 16 RPM |
| **Ponder** | Yes |

</div>

The **Rotary Limiter** converts continuous input rotation into a **limited angular
travel** on its output – useful for flaps, doors, turrets, steering linkages or any
mechanism that must only swing so far.

## How it works

* The **rear shaft** is the **input**. The **facing side** is an independent **output**.
* The Limiter stores input rotation as a **target angle** and moves the output towards
  it at **no more than 16 RPM**.
* At the configured **Maximum Angle** the output **stops**, even while the input keeps
  rotating.
* **Reverse** the input to move the output back towards the same limit in the opposite
  direction.

## Configuration

Set the **Maximum Angle** with the value setting on **any side of the housing** around
the shaft. Range **5° to 360°** in 5° steps, default **45°**.

## Recipe

--8<-- "recipes/rotary_limiter.md"
