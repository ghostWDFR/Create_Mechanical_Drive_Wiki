# Mechanical Jack

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Mechanical Jack"><img src="../../assets/items/mechanical_jack.png" alt="Mechanical Jack"></span>Mechanical Jack</span></div>

<div class="cmd-infobox" markdown>

![Mechanical Jack](../assets/images/mechanical-jack.webp)

| | |
| --- | --- |
| **Type** | Kinetic linear actuator |
| **Travel** | 1 or 2 blocks |
| **Speed** | 1/4096 block per RPM per tick |
| **Works on** | Sable sublevels |
| **Mounting** | Any of the 6 faces |

</div>

The **Mechanical Jack** is a shaft-driven screw jack. Mounted under a vehicle, it pushes
a **physical jack head** against the ground and **lifts the vehicle** – for changing
tires, servicing the running gear or simply parking a tank with its tracks in the air.

![A tank lifted for maintenance](../assets/images/gallery-tank-lifted.webp){ .cmd-shot }

## Placement

* The Jack can be mounted on **any face** of a block – floor, ceiling or walls. The head
  extends away from the mounting face.
* It has **one input shaft**. Rotation on that shaft drives the jack.

## Operation

* **Rotate the input** one way to **extend**, the other way to **retract**.
* Extension speed is proportional to the input speed:
  *1/4096 block per RPM per tick*.

| Input speed | Time for 1 block | Time for 2 blocks |
| --- | --- | --- |
| 32 RPM | 6.4 s | 12.8 s |
| 64 RPM | 3.2 s | 6.4 s |
| 128 RPM | 1.6 s | 3.2 s |
| 256 RPM | 0.8 s | 1.6 s |

* The jack stops at its **Max Extension**; when the input stops, the head holds its
  position.

### Max Extension

A value setting on the jack (*Length*): **1 block** or **2 blocks** (default 2).

## On Sable sublevels

The lifting force only matters on a moving body. When the jack is part of a **Sable
sublevel**, its head becomes a separate physical part connected to the jack by a strong
motorised constraint – it pushes against the ground (or whatever is under it) and lifts
the whole vehicle.

!!! warning "Static ↔ physics transitions"
    The extended head is not preserved when a vehicle is fully converted between a
    static build and a physics body. Retract the jack before disassembling or
    reassembling the vehicle.

## Recipe

--8<-- "recipes/mechanical_jack.md"
