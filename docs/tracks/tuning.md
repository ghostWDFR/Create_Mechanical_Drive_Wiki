# Tuning Tracked Suspension

![Tuning a tracked vehicle](../assets/images/tune-tracks.webp){ .cmd-shot }

Each **Torsion Bar Mount** (and Long Torsion Bar Mount) has its own suspension settings.
Three tools work on them.

## Spring Tuning Wrench – strength and rest angle

With the [Spring Tuning Wrench](../tools/spring-tuning-wrench.md):

| Mode on the wrench | Effect on a torsion mount | Range | Default | Step |
| --- | --- | --- | --- | --- |
| **Spring Strength** | Stiffness of the torsion bar (multiplier) | 0.1× – 4× | 0.65× | 0.05 |
| **Rest Length** | **Rest angle** of the arm | −20° – +50° | +30° | 5° |
| **Reset Settings** | Restores the defaults | – | – | – |

The other wrench modes (damping, impulse, alignment, physics mode) are strut-only and
show *"This setting is not available for Drive Wheel Mounts"*.

The rest angle is the angle the arm settles at under no load; changing it raises or
lowers the hull on its road wheels. Adjust in small steps and watch the ride height.

## Screwdriver – full suspension tuning

The [Screwdriver](../tools/screwdriver.md) adjusts the remaining multipliers of the
suspension model. (Spring strength of a torsion mount is set with the Spring Tuning
Wrench, not the Screwdriver.)

| Setting | Range | Default | Step |
| --- | --- | --- | --- |
| Damping | 0.1× – 4× | 0.75× | 0.05 |
| Bump Clearance | 0.1× – 4× | 1× | 0.05 |
| Bump Force | 0.1× – 4× | 1× | 0.05 |
| Maximum Impulse | 0.1× – 4× | 1× | 0.05 |
| Drive Force | 0.1× – 4× | 1× | 0.1 |
| Grip | 0.1× – 4× | 1× | 0.05 |

## Adjustment Wrench – presets on paper

![Tank Suspension paper](../assets/images/tank-suspension-paper.webp){ align=right width="340" }

Tuning ten road wheels one by one is tedious. Tune one mount, then:

1. Switch the [Adjustment Wrench](../tools/adjustment-wrench.md) to **Copy**, hold an
   empty **Paper** in the other hand and use the tuned mount. The paper becomes a
   **Tank Suspension** preset listing all values.
2. Switch to **Paste**, keep the paper in the other hand and use another mount.

Each sheet is used up when pasted (you get a blank Paper back). Copy onto a **stack** of
Paper – the whole stack is written at once – and paste one sheet per mount.

<div style="clear: both"></div>
