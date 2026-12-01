# Car Gearbox

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Gearbox Front Input"><img src="../../assets/items/car_gearbox_input.png" alt="Gearbox Front Input"></span>Gearbox Front Input</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Gearbox Rear Speed Stage"><img src="../../assets/items/car_gearbox_speed.png" alt="Gearbox Rear Speed Stage"></span>Gearbox Rear Speed Stage</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Axial Gearbox Lever"><img src="../../assets/items/gearbox_lever_axial.png" alt="Axial Gearbox Lever"></span>Axial Gearbox Lever</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Linear Gearbox Lever"><img src="../../assets/items/gearbox_lever_linear.png" alt="Linear Gearbox Lever"></span>Linear Gearbox Lever</span></div>

<div class="cmd-infobox" markdown>

![Car Gearbox with axial lever](../assets/images/car-gearbox.webp)

| | |
| --- | --- |
| **Type** | Two-block manual gearbox |
| **Parts** | Front Input, Rear Speed Stage, Lever |
| **Gears** | R · N · 1 · 2 · 3 |
| **Stress impact** | 4 SU/RPM × \|ratio\| |
| **Redstone** | Forces NEUTRAL |
| **Ponder** | Yes (3 scenes, tag *Gearboxes*) |

</div>

The **Car Gearbox** is a manual gearbox for wheeled vehicles. It consists of two
halves – the **Gearbox Front Input** and the **Gearbox Rear Speed Stage** – and is
shifted with one of two **levers** mounted on top.

## Gears

| Position | Multiplier | 64 RPM input → output |
| --- | --- | --- |
| **REVERSE** | −0.5× | 32 RPM, opposite direction |
| **NEUTRAL** | 0× | 0 RPM – input turns, output stands still |
| **FIRST** | 0.5× | 32 RPM |
| **SECOND** | 1.0× | 64 RPM |
| **THIRD** | 1.5× | 96 RPM |

The gearbox's **stress impact scales with the absolute multiplier** (4 SU/RPM × |ratio|),
so third gear is noticeably heavier on the network than first.

The output never exceeds Create's maximum rotation speed (**256 RPM** by default): if
the input times the ratio would go faster, the output is held at the limit instead of
breaking the next block. A 200 RPM input in third gear gives 256 RPM, not 300.

## Assembly

1. Place the **Rear Speed Stage** first. Its *facing* must point **towards** where the
   front input half will be.
2. Place the **Front Input** in front of it. A valid pair has the speed stage **behind**
   the input and **both halves using the same facing**.
3. If the halves are turned incorrectly, the speed stage cannot find the input and stays
   in **NEUTRAL**.
4. Mount **one lever** on top of the **front input** half. It must face along the same
   axis as the gearbox.

### Power flow

* Feed rotation into the Front Input from its **front side** (the side it faces).
* The gearbox runs along a single axis: the converted rotation leaves at the **far end
  of the Rear Speed Stage**.
* When you place either half next to an existing shaft, it automatically lines up with
  that shaft.

## Levers

Both levers send the selected gear to the input block – use whichever you like.
They are operated by **dragging**: empty main hand, hold ++"RMB"++ on the lever knob,
move the mouse, release.

=== "Axial Gearbox Lever"

    An **H-pattern** shifter.

    ```
      1   2   3
      |   |   |
      +---+---+
      |   |
      N   R
    ```

    Drag the stick through the gate into the desired slot.

=== "Linear Gearbox Lever"

    A **straight gear scale** – slide the handle along one line:

    ```
    R — N — 1 — 2 — 3
    ```

## Settings and redstone

* **Output Rotation Direction** – the rear speed stage has a value setting that
  chooses *Clockwise* or *Counter-clockwise* output. Use it to invert the final rotation
  without rebuilding the drivetrain.
* **Redstone** – any redstone signal on the **rear speed stage** forces **NEUTRAL**,
  even when the lever selects a gear. Use it as a clutch pedal or a parking brake.

## Goggle information

With Engineer's Goggles the gearbox shows the **requested gear** (lever position), the
**active gear**, the **ratio**, **input and output speed** and the **network stress**.

## Recipes

Both halves are made in a **Mechanical Crafter**.

=== "Front Input"

    --8<-- "recipes/car_gearbox_input.md"

=== "Rear Speed Stage"

    --8<-- "recipes/car_gearbox_speed.md"

=== "Axial Lever"

    --8<-- "recipes/gearbox_lever_axial.md"

=== "Linear Lever"

    --8<-- "recipes/gearbox_lever_linear.md"
