# Guide: Your First Car

This guide walks through a minimal four-wheeled car: an engine drives the rear wheels
through a gearbox, and a steering wheel turns the front wheels. It does not try to be
pretty – once it works, rebuild it in your own style.

![A wheeled vehicle](../assets/images/banner-running-gear.webp){ .cmd-shot }

## Parts list

| Qty | Part | Purpose |
| --- | --- | --- |
| 1 | [Engine](../power/engine.md) | Power source (64 RPM) |
| 1 | Lava bucket (or a [Service Tank](../utilities/service-tank.md) with lava) | Fuel |
| 1 | [Mechanical Starter](../power/mechanical-starter.md) or [Hand Crank](../power/hand-crank.md) | Starts the engine |
| 1 + 1 | [Gearbox Front Input](../transmissions/car-gearbox.md) + Gearbox Rear Speed Stage | Gear selection |
| 1 | [Axial or Linear Gearbox Lever](../transmissions/car-gearbox.md#levers) | Shifting |
| 2 | [Steering Wheel Mount](../wheels/wheel-mounts.md) (front) | Steered, suspended wheels |
| 2 | [Steering Wheel Mount](../wheels/wheel-mounts.md) or [Double Wheel Mount](../wheels/wheel-mounts.md) (rear) | Driven wheels |
| 4 | Tires – [Offroad tires or Mechanical Drive tires](../wheels/tires.md) | Contact with the ground |
| 1 | [Steering Wheel](../power/steering-wheel.md) | Steering input |
| 1 | [Seat](../utilities/seats.md) | Driver's seat |
| – | Create Shafts, Cogwheels, casing / frame blocks | Chassis and power routing |

## 1. Build the chassis

Lay out a rectangular frame. Leave room for two wheel mounts on each side at the front
and at the rear. Wheel mounts must face **outwards**. A mount's wheel face points
**towards you** when you place it, so stand outside the car and look at the chassis.
If a shaft already sits next to the spot, the mount turns its drive side towards that
shaft automatically. Sneak while placing to reverse the orientation.

## 2. Install the power line

1. Place the **Engine**. Its shaft runs through the front and back of the block.
2. Connect the engine shaft to the **front** of the **Gearbox Front Input**.
3. Place the **Gearbox Rear Speed Stage** directly behind the input. Both halves must
   use the same facing – see the [assembly rules](../transmissions/car-gearbox.md#assembly).
4. Put a **lever** on top of the front input half.
5. Route the gearbox output to the rear wheel mounts. A single mount is driven from the
   shaft on its **back side**; a double mount takes the shaft straight through.

!!! tip
    Use a [Shaft Distributor](../transmissions/shaft-distributors.md) to split one
    output shaft into left and right shafts for the two rear wheels.

## 3. Install steering

1. Place the **Steering Wheel** in front of the driver's seat.
2. Run a shaft from the steering wheel to the **side** of the first front
   **Steering Wheel Mount** – the side shaft is the steering input.
3. Continue the same shaft line out of the other side of the mount to the second front
   mount. Steering rotation is passed through, so both wheels turn together.
4. Adjust the **Steering Input Angle** on the mounts if the wheels turn too much or
   too little for one turn of the wheel.

## 4. Fit the tires

Use a tire on the **wheel face** (or the bottom face) of every mount. An empty hand
on the same face removes it again.

## 5. Assemble and drive

1. Place the **Seat** and sit on it.
2. Assemble the build into a **Sable sublevel** using the assembly tools from Create:
   Aeronautics.
3. Fill the engine with lava and press the **Mechanical Starter** (or turn the crank).
4. Drag the gearbox lever into **FIRST** – the car starts moving.
5. Drag the **Steering Wheel** to steer.

!!! warning "Overstress"
    If nothing moves, check the network with Engineer's Goggles. A single engine
    provides 4096 SU at 64 RPM. Higher gears multiply the gearbox stress impact.

## Next steps

* Tune the suspension with the [Screwdriver](../tools/screwdriver.md).
* Move the wheels sideways, forward or up with the [Adjustment Wrench](../tools/adjustment-wrench.md).
* Add more engines – up to three engines in a row share fuel and power.
