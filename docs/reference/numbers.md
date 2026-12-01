# Numbers at a Glance

All values below are taken from the mod's source code (version 1.0.0). Stress values
marked *per RPM* are multiplied by the current speed, exactly like Create's own values.

## Generators

| Block | Speed | Capacity | Notes |
| --- | --- | --- | --- |
| Engine | 64 RPM | 64 SU/RPM (4096 SU) | 8 SU/RPM impact while being started; up to 3 per group |
| Stirling Engine Output | 256 RPM | 1 SU/RPM (256 SU) | Slows in 12.5 % steps above 70 % heat |
| Flywheel | – | +512 SU each at ≥ 64 RPM | 4 effective per shaft, extra ones cost 256 SU |
| Hand Crank | 32 RPM | 16 SU/RPM (512 SU) | Short pulse per use |
| Mechanical Starter | 32 RPM | 16 SU/RPM (512 SU) | 4-tick impulse |
| Steering Wheel | 2 – 32 RPM | 4 SU | Speed follows turning rate |

## Fuel and heat

| Value | Amount |
| --- | --- |
| Engine lava storage | 1000 mB per engine |
| Engine consumption | 1 engine: 20 mB/s · 2: 40 mB/s · 3: 80 mB/s |
| Stirling heat to full | 12 000 ticks (10 min) |
| Stirling cooling | 2× faster than heating |
| Stirling slowdown starts | 70 % heat |
| Heater item damage | ≥ 70 % heat, once per second |
| Heater item cooling in water | 20× faster than in the inventory |
| Service Tank | 6000 mB + one Fluid Tank capacity per linked tank (max 2) |

## Transmissions

| Block | Ratio | Stress impact |
| --- | --- | --- |
| Car Gearbox | R −0.5 · N 0 · 1st 0.5 · 2nd 1.0 · 3rd 1.5 | 4 SU/RPM × \|ratio\| |
| Gear Reducer | 1× – 4× | 2 SU/RPM × ratio |
| Tank Transmission Housing | 1:1 | 2 SU/RPM |
| Tank Transmission Distributor | 1:1, steered | 6 SU/RPM |
| Worm Gear | 1:4, capacity ×4 / ×2 / ×1.5 / ×1 | Back-drive destroys cogwheel above 1024 SU |
| Small Worm Gear | 1:8, capacity ×8 / ×4 / ×2 / ×1 | Back-drive destroys cogwheel above 1024 SU |
| Rotary Limiter | output ≤ 16 RPM | Angle 5° – 360°, default 45° |

## Connections

| Connection | Limit | Value |
| --- | --- | --- |
| Drive Chain | Gears per loop | 2 – 64 |
| | Loop size | 10 blocks |
| | Cost | ≈ 0.4 Drive Chain per block of chain |
| | Cross-sublevel | 2 gears, orientation within ~20° |
| Cardan Shaft | Length at placement | 2 – 6 blocks including joints |
| | Max bend | 80° per end |
| | Elastic pull | from 4 blocks between centres |
| | Breaks | > 5.5 blocks, > 80°, < 1 block |
| Rigid Link | Centre distance | adjacent – 10 blocks |
| | Links per joint | 2 Free or 1 Limited |
| | Breaks | length ±1 block; Free: 45° behind face; Limited: 1 block out of plane or 45° axis divergence |
| Suspension Strut | Length | 1 – 5 blocks |
| | Joint bend | 80° |

## Wheels and tracks

| Setting | Range | Default | Step |
| --- | --- | --- | --- |
| Max wheel steering angle | ±45° | – | – |
| Steering Input Angle | 5° – 360° | 90° | 5° |
| Suspension Strength (value setting) | 5 – 180 | 10 | – |
| Screwdriver multipliers | 0.1× – 4× | 1× | 0.05 (Drive Force 0.1) |
| Wheel height offset | −0.75 – +0.75 blocks | 0 | 0.125 |
| Wheel forward/back, left/right offset | −1.0 – +1.5 blocks | 0 | 0.125 |
| Idler axle offset | ±0.25 block | 0 | 1/16 |
| Torsion arm length | 0.5 block (Long: 1 block) | – | – |
| Torsion rest angle | −20° – +50° | +30° | 5° |
| Torsion spring multiplier | 0.1× – 4× | 0.65× | 0.05 |
| Track link length | 0.5 block | – | – |
| Tank steering limit | −360° – 360° | 180° | – |

## Suspension Strut tuning

| Setting | Range | Default | Step |
| --- | --- | --- | --- |
| Spring Strength | 0.25 – 16 | 8 | 0.25 |
| Rest Length | 1 – 5 blocks | installed length | 0.25 |
| Damping | 0 – 12 | 1 | 0.25 |
| Maximum Impulse | 4 – 256 | 64 | 4 |
| Alignment Strength | 0.25 – 16 | 8 | 0.25 |
| Physics Mode | Align / Axial / Installation Axis | Align | – |

## Utilities

| Block | Value |
| --- | --- |
| Mechanical Jack | 1 or 2 blocks travel; 1/4096 block per RPM per tick |
| Seat backrest | −45° (folded) to +22.5° (reclined) |
