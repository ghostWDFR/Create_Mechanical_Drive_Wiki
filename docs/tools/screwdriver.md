# Screwdriver

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Screwdriver"><img src="../../assets/items/screwdriver.png" alt="Screwdriver"></span>Screwdriver</span></div>

The **Screwdriver**
fine-tunes the suspension and traction model of wheel mounts and torsion mounts. Every
setting is a **multiplier** on top of the mount's base behaviour.

## Controls

* ++"RMB"++ in the air – next mode, **sneak** – previous mode.
* ++"RMB"++ on a mount – increase the selected value, **sneak** – decrease it.

## Modes

| Mode | Range | Default | Step | What it does |
| --- | --- | --- | --- | --- |
| **Spring Strength** | 0.1× – 4× | 1× | 0.05 | Stiffness of the suspension spring. Higher = less sag, harsher ride. |
| **Damping** | 0.1× – 4× | 1× | 0.05 | How quickly oscillations die out. Low = bouncy, high = stiff and planted. |
| **Bump Clearance** | 0.1× – 4× | 1× | 0.05 | How much obstacle height the wheel absorbs before it reacts with a bump impulse. |
| **Bump Force** | 0.1× – 4× | 1× | 0.05 | Strength of the impulse when the wheel hits a step or obstacle. |
| **Maximum Impulse** | 0.1× – 4× | 1× | 0.05 | Upper limit of the force a wheel may apply in one tick – protects light vehicles from being launched. |
| **Drive Force** | 0.1× – 4× | 1× | 0.1 | How strongly the wheel pushes the vehicle when driven. |
| **Grip** | 0.1× – 4× | 1× | 0.05 | Lateral and longitudinal friction of the tire. |
| **Reset** | – | – | – | Restores all values of the mount to default. |

## Which mounts support which settings

| Mount | Spring | Other settings |
| --- | --- | --- |
| Steering Wheel Mount, Double Steering / Double Wheel Mount | Yes | Yes |
| Offroad Wheel Mount | Yes | Yes |
| Rigid, Rigid Steering, Double Rigid (Steering) Wheel Mount | – | Yes |
| Torsion Bar Mount, Long Torsion Bar Mount | – (use the [Spring Tuning Wrench](spring-tuning-wrench.md)) | Yes |

Using a mode a mount does not support shows *"This setting is not available for this
Mount"*.

!!! tip "Copy instead of repeating"
    Tune one mount, then copy its settings to the others with the
    [Adjustment Wrench](adjustment-wrench.md).

## Recipe

--8<-- "recipes/screwdriver.md"
