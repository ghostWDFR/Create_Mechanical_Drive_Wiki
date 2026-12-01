# FAQ & Troubleshooting

## Power

??? question "My Engine has lava but does not start."
    Fuel alone does not start an Engine. Give it a short external rotation – press a
    [Mechanical Starter](../power/mechanical-starter.md) or turn a
    [Hand Crank](../power/hand-crank.md) connected to its shaft. Also check that no
    redstone signal reaches **any** engine of the group.

??? question "The Engine stopped after a redstone pulse and does not restart."
    That is intended. Redstone stops the group; removing the signal does not restart it.
    Use the starter again.

??? question "My fourth engine does nothing."
    A group has at most three engines. Split long rows into separate groups.

??? question "The Stirling Engine slows down by itself."
    Its Heater is above 70 % heat. Remove the Blaze Burner for a while or put the
    [Heater Cover](../power/stirling-engine.md#heater-cover) on.

??? question "My Hand Crank broke when I used it."
    The Mechanical Drive Hand Crank is **inline** – both ends of its axis must be
    connected to kinetic components (not to a Create Hand Crank).

## Vehicles

??? question "The wheels turn but the vehicle does not move."
    Wheel and torsion mounts only push on a **Sable sublevel**. Assemble the vehicle
    first. If it is already assembled, check that tires are installed and touching the
    ground, and that the network is not overstressed.

??? question "The car drives backwards in first gear."
    Use the **Output Rotation Direction** setting on the gearbox's rear speed stage, or
    start the engine in the other direction.

??? question "My steering turns the wheels the wrong way."
    Steering direction follows the steering shaft rotation. Reverse the shaft between the
    steering wheel and the mounts, or – on a tank – set a negative *Maximum Steering
    Angle*.

??? question "The wheels turn too far / not far enough."
    Change the **Steering Input Angle** on each steering mount. It is the amount of
    steering-shaft rotation needed for the full 45° lock.

??? question "The vehicle bounces / sags."
    Raise **Damping** with the [Screwdriver](../tools/screwdriver.md) against bouncing;
    raise **Spring Strength** or **Suspension Strength** against sagging.

## Tracks

??? question "\"Select at least one suspended drive wheel.\""
    A track needs at least one Road Wheel on a Torsion Bar Mount.

??? question "\"All wheels must face the same way and share one track plane.\""
    All mounts of one track must face the same direction and sit in the same vertical
    plane as the sprocket.

??? question "How do I remove a track?"
    Use the Sprocket Mount's front face with an empty hand. The links are returned.

## Connections

??? question "My Cardan Shaft turned red."
    The two ends are close to the breaking distance (5.5 blocks). Reduce the load or
    bring the bodies closer.

??? question "My chain between two vehicles broke."
    Cross-sublevel chains break when the bodies rotate away from each other (more than
    about 20°), shift out of plane or stretch the chain. The Drive Chains are refunded.

??? question "Where do I get Chain Gears?"
    In version 1.0.0 Chain Gears have no crafting recipe and are available from the
    creative tab.

## Tools

??? question "\"Renamed paper cannot store machine settings.\""
    Use a fresh, unnamed Paper for copying.

??? question "My settings sheet disappeared after pasting."
    Pasting uses up one sheet. Copy onto a stack of Paper to get many sheets at once.
