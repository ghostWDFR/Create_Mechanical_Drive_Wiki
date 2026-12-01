# Guide: Your First Tank

A tracked vehicle needs three things: power, a **Tank Transmission** that splits it into
a left and a right output with skid steering, and two **tracks**.

![Tracked vehicles](../assets/images/banner-track-presets.webp){ .cmd-shot }

## Parts list

| Qty | Part | Purpose |
| --- | --- | --- |
| 1–3 | [Engine](../power/engine.md) or a [Stirling Engine](../power/stirling-engine.md) | Power |
| 1 | [Assembled Tank Transmission Distributor](../transmissions/tank-transmission.md) | Splits power left / right |
| 1 | [Assembled Tank Transmission Steering Unit](../transmissions/tank-transmission.md) | Skid steering |
| 0+ | [Assembled Tank Transmission Housing](../transmissions/tank-transmission.md) | Carries rotation straight through |
| 1 | [Steering Wheel](../power/steering-wheel.md) | Steering input |
| 2 | [Sprocket Mount](../tracks/running-gear.md#sprocket-mount) + [Sprocket Wheel](../tracks/running-gear.md#sprocket-wheel) | Drives each track |
| 2 | [Idler Wheel Mount](../tracks/running-gear.md#idler-wheel-mount) + [Idler Wheel](../tracks/running-gear.md#idler-wheel) | Returns the track at the other end |
| 6–10 | [Torsion Bar Mount](../tracks/running-gear.md#torsion-bar-mount) + [Road Wheel](../tracks/running-gear.md#road-wheels) | Suspended road wheels |
| 0+ | [Support Roller](../tracks/running-gear.md#support-roller) | Holds the upper run of the track |
| many | [Narrow or Wide Track Links](../tracks/assembly.md) | The track itself |

## 1. Lay out the running gear

On **each side** of the hull, in one vertical plane:

1. A **Sprocket Mount** at one end (usually the rear) with a **Sprocket Wheel**.
2. Several **Torsion Bar Mounts** with **Road Wheels** along the bottom.
3. An **Idler Wheel Mount** with an **Idler Wheel** at the other end.
4. Optionally **Support Rollers** on top of the torsion mounts.

All wheels of one track must face the same way and lie in one plane.

![Torsion mounts with road wheels](../assets/images/torsion-mounts.webp){ .cmd-shot }

## 2. Install the transmission

1. Build the **Distributor** in the middle of the hull. Feed engine power into its input.
2. Its **left and right outputs** go to the two sprocket mounts.
3. Attach the **Steering Unit** to the Distributor (beside it or on top of it).
4. Connect a **Steering Wheel** to the steering input of the Steering Unit.

![Assembled tank transmission](../assets/images/tank-transmission.webp){ .cmd-shot }

## 3. Assemble the tracks

1. Hold a stack of **Track Links**.
2. Use them on the **Sprocket** to start.
3. Use them on every **road wheel** and the **idler** *in order around the loop*.
4. Use them on the **Sprocket** again to finish. The required number of links is
   consumed.

Details and error messages are explained on [Assembling a Track](../tracks/assembly.md).

![Finished tracks](../assets/images/banner-tracks-built.webp){ .cmd-shot }

## 4. Drive

1. Assemble the hull into a **Sable sublevel**.
2. Start the engine.
3. With the steering wheel centred both tracks run at the same speed – the tank drives
   straight.
4. Turn the steering wheel: one track slows down. At full lock it reverses and the tank
   turns on the spot.

## Next steps

* Tune spring strength and rest angle of the torsion mounts with the
  [Spring Tuning Wrench](../tools/spring-tuning-wrench.md).
* Copy suspension settings between mounts with the
  [Adjustment Wrench](../tools/adjustment-wrench.md).
* Lift the tank for maintenance with a [Mechanical Jack](../utilities/mechanical-jack.md).
