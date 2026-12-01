# Tank Transmission

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Tank Transmission Frame"><img src="../../assets/items/tank_transmission_frame.png" alt="Tank Transmission Frame"></span>Tank Transmission Frame</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Tank Transmission Housing"><img src="../../assets/items/tank_transmission_housing.png" alt="Tank Transmission Housing"></span>Tank Transmission Housing</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Tank Transmission Distributor"><img src="../../assets/items/tank_transmission_distributor.png" alt="Tank Transmission Distributor"></span>Tank Transmission Distributor</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Tank Transmission Steering Unit"><img src="../../assets/items/tank_transmission_steering.png" alt="Tank Transmission Steering Unit"></span>Tank Transmission Steering Unit</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Assembled Tank Transmission Housing"><img src="../../assets/items/tank_transmission_housing_assembled.png" alt="Assembled Tank Transmission Housing"></span>Assembled Tank Transmission Housing</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Assembled Tank Transmission Distributor"><img src="../../assets/items/tank_transmission_distributor_assembled.png" alt="Assembled Tank Transmission Distributor"></span>Assembled Tank Transmission Distributor</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Assembled Tank Transmission Steering Unit"><img src="../../assets/items/tank_transmission_steering_assembled.png" alt="Assembled Tank Transmission Steering Unit"></span>Assembled Tank Transmission Steering Unit</span></div>

<div class="cmd-infobox" markdown>

![Tank Transmission](../assets/images/tank-transmission.webp)

| | |
| --- | --- |
| **Type** | Modular transmission |
| **Modules** | Housing, Distributor, Steering Unit |
| **Stress impact** | Housing 2 SU/RPM, Distributor 6 SU/RPM |
| **Steering range** | −360° – 360° (default 180°) |
| **Ponder** | Yes (4 scenes, tag *Tank Transmission*) |

</div>

The **Tank Transmission** is a modular drivetrain for tracked vehicles. It takes one
input, splits it into separate **left and right outputs** and lets a steering wheel
change the speed of each side – classic **skid steering**, all the way to turning on
the spot.

## Modules and the frame

All modules are installed inside a common **Tank Transmission Frame**.

<div class="cmd-gallery cmd-clear" markdown>

![Empty frame](../assets/images/tank-transmission-frame.webp)

![Frame with a Housing installed](../assets/images/tank-transmission-housing.webp)

</div>

There are two ways to get an assembled module:

* **In the world** – place a Frame and use an inner component (Housing, Distributor or
  Steering) on it to install it.
* **In the crafting grid** – craft the inner component above a Frame to get an
  *Assembled* module item directly.

| Module | Function |
| --- | --- |
| **Housing** | Carries rotation **straight through** the transmission. Use it to lengthen the transmission or to route power past the steering. |
| **Distributor** | Takes **one input** and creates separate **left and right outputs**. Without steering, both sides receive the same rotation. |
| **Steering Unit** | Reads a steering input (e.g. a [Steering Wheel](../power/steering-wheel.md)) and tells the Distributor how to split speed between the sides. |

Modules can also be **stacked vertically** – for example a Steering Unit on top of a
Distributor or on top of a Housing that sits on a Distributor.

## Steering

1. Connect a **Steering Unit** to the Distributor – beside it, or vertically above the
   Distributor or a Housing.
2. Connect a **Steering Wheel** (or any kinetic source) to the Steering Unit's steering
   input.
3. Turning the steering input accumulates a **steering angle**, limited by the
   *Maximum Steering Angle* setting.

The steering angle is converted into speed multipliers for the two outputs. The response
is progressive (quadratic) so small corrections stay gentle:

| Steering (fraction of max) | Inner track | Outer track | Result |
| --- | --- | --- | --- |
| 0 % (centred) | 1.0× | 1.0× | Straight |
| 50 % | 0.5× | 1.25× | Gentle turn |
| ~71 % | 0.0× | 1.5× | Turn around the inner track |
| 100 % | **−1.0×** | 1.0× | **Pivot turn on the spot** |

Turn the wheel the other way to pivot in the opposite direction. Multipliers are
rounded to steps of 1/32.

### Maximum Steering Angle

A value setting on the Steering Unit: how far (in degrees of input rotation) the
steering must be turned to reach full lock. Range **−360° to 360°**, default **180°**.
A **negative** value inverts the steering direction – handy if your steering wheel is
mounted the other way round.

## Goggle information

* **Stress Impact** of each module.
* **Steering Angle** of the Steering Unit.

## Recipes

=== "Frame"

    --8<-- "recipes/tank_transmission_frame.md"

=== "Housing"

    --8<-- "recipes/tank_transmission_housing.md"

    --8<-- "recipes/tank_transmission_housing_from_components.md"

=== "Distributor"

    --8<-- "recipes/tank_transmission_distributor.md"

    --8<-- "recipes/tank_transmission_distributor_from_components.md"

=== "Steering Unit"

    --8<-- "recipes/tank_transmission_steering.md"

    --8<-- "recipes/tank_transmission_steering_from_components.md"
