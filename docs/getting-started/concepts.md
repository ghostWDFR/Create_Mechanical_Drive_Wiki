# Core Concepts

This page explains the ideas that the rest of the documentation relies on. If you
already know Create well, skim the sections on **Sable sublevels** and **shared
controls**.

## Rotation and stress

Mechanical Drive is built entirely on Create's kinetic system.

* **Speed** is measured in **RPM**. Its sign is the direction of rotation.
* **Stress** is measured in **SU**. Generators add *stress capacity*, consumers add
  *stress impact*. If impact exceeds capacity the whole network overstresses and
  stops.
* Most numbers in this documentation are given **per RPM**, exactly like Create's own
  stress values. A block with a capacity of *16 SU per RPM* running at 32 RPM provides
  16 × 32 = 512 SU.

Use Create's **Engineer's Goggles** to see speed, stress and the extra information
that many Mechanical Drive blocks add (fuel, heat, active gear, steering angle…).

## Sable sublevels

Vehicles in this mod are **physics bodies** provided by **Sable** – a *sublevel* is a
group of blocks that is simulated as one rigid object and can drive, tilt, fall and
collide. Create: Aeronautics (Simulated / Offroad) provides the tools that turn a
build into such a body.

What this means for Mechanical Drive:

| Mechanism | In the normal world | On a Sable sublevel |
| --- | --- | --- |
| Kinetic parts (gearboxes, engines, clutches…) | Work normally | Work normally |
| Wheel mounts & torsion mounts | Render, rotate, accept tires | **Push the vehicle**: suspension, traction, steering |
| Mechanical Jack | Rotates, but has nothing to lift | Extends a physical head that lifts the body |
| Drive Chain, Cardan Shaft, Rigid Link, Suspension Strut | Connect blocks in the same world | Can also connect **two different sublevels**, or a sublevel to the world |

![Connections between sublevels](../assets/images/banner-sublevels.webp){ .cmd-shot }

!!! note "Cross-sublevel links have limits"
    Links between separate bodies follow their live positions every tick. Each one has
    a breaking condition (distance, angle or plane). When a limit is exceeded the link
    breaks and its item is **returned**, never lost. The limits are listed on each
    page.

## Shared controls

Many blocks share the same interaction patterns. Learning them once saves a lot of
reading later.

### Value boards (scrolling)

Configurable blocks use Create's standard **value settings** – the same small slot
you know from the Rotation Speed Controller. Look at the highlighted slot on the block
and adjust it exactly as you would in Create (scroll / value board).

| Block | Setting | Range |
| --- | --- | --- |
| [Gear Reducer](../transmissions/gear-reducer.md) | Gear Ratio | 1× – 4× |
| [Rotary Limiter](../transmissions/rotary-limiter.md) | Maximum Angle | 5° – 360° (5° steps) |
| [Overrunning Clutch](../transmissions/overrunning-clutch.md) | Allowed Rotation | Clockwise / Counter-clockwise |
| [Car Gearbox](../transmissions/car-gearbox.md) (rear stage) | Output Rotation Direction | Clockwise / Counter-clockwise |
| [Tank Transmission Steering](../transmissions/tank-transmission.md) | Maximum Steering Angle | −360° – 360° |
| [Steering wheel mounts](../wheels/wheel-mounts.md) | Steering Input Angle, Suspension Strength | 5° – 360°, 5 – 180 |
| [Mechanical Jack](../utilities/mechanical-jack.md) | Max Extension | 1 or 2 blocks |

### Drag controls

The **Steering Wheel**, both **Gearbox Levers** and the **Seat** backrest are
operated by *dragging*: look at the block with an **empty main hand**, hold ++"RMB"++
and move the mouse. Release to let go. Only one player can drag a control at a time,
and you must stay within interaction range.

### Two-click placement items

The **Drive Chain**, **Cardan Shaft**, **Free / Limited Rigid Link**, **Suspension
Strut** and **Track Links** are placed in several clicks: select the first point,
then the next ones. A preview is rendered while you select. The item is consumed only
when a valid connection is completed.

| Item | Cancel a pending selection |
| --- | --- |
| Cardan Shaft | Attack (++"LMB"++) |
| Rigid Links | Attack (++"LMB"++) |
| Suspension Strut | Attack (++"LMB"++), or sneak-use |
| Drive Chain | Sneak-use, or stop holding the chain |
| Track Links | Use the item in the air, or switch to another item |

### Wrench

Create's **Wrench** rotates most blocks, flips torsion mounts and, when used while
sneaking, picks blocks up. Sneak-wrenching any endpoint of a chain, cardan shaft,
link or strut removes the whole connection and returns its item.

### Dyes

Use any of the supported dyes directly on a block to recolour it:

* **Steering Wheel** and **Seats** – black, blue, gray, green, red, yellow.
* **Shaft Rotation Indicator** – all 16 vanilla colours.

## Creative tab

Everything lives in one creative tab, **Create Mechanical Drive**, split into four
illustrated sections:

| Section | Contents |
| --- | --- |
| **Transmissions** | Car Gearbox, Tank Transmission modules, Engine, Stirling Engine parts, Gearbox Levers, Steering Wheel |
| **Running Gear** | Track mounts and wheels, Track Links, Wheel Mounts, Tires, Screwdriver, Adjustment Wrench, Spring Tuning Wrench |
| **Components** | Service Tank, clutches, reducers, distributors, Rotary Limiter, Starter, Jack, Hand Crank, worm and angle gears, indicators, chains, Cardan Shaft, Struts, Rigid Links, Seats |
| **Crafting Components** | Intermediate items such as Iron Rod, Bearing Element, Torsion Bars, wheel discs and link elements |

## Ponder

![Ponder scenes](../assets/images/banner-ponders.webp){ .cmd-shot }

Almost every block has one or more animated **Ponder** scenes. Hover over the item and
hold ++w++. Ponder tags group related scenes: **Gearboxes**, **Rigid Links** and
**Tank Transmission**.
