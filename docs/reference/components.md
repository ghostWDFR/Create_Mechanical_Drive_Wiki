# Crafting Components

Intermediate items used only in recipes. They live in the **Crafting Components**
section of the creative tab.

| Item | Used for |
| --- | --- |
| ![](../assets/items/iron_rod.png){ .cmd-icon } **Iron Rod** | Tools, road wheels, track links, torsion bars, Suspension Strut |
| ![](../assets/items/bearing_balls.png){ .cmd-icon } **Bearing Balls** | Bearing Element |
| ![](../assets/items/bearing_element.png){ .cmd-icon } **Bearing Element** | Sprocket / Idler / Torsion mounts, Tank Wheel Base, Limited Link Element |
| ![](../assets/items/short_torsion_bar.png){ .cmd-icon } **Short Torsion Bar** | Torsion Bar Mount |
| ![](../assets/items/torsion_mount.png){ .cmd-icon } **Torsion Mount** (component) | Torsion Bar Mount |
| ![](../assets/items/long_torsion_bar.png){ .cmd-icon } **Long Torsion Bar** | Long Torsion Bar Mount |
| ![](../assets/items/long_torsion_mount.png){ .cmd-icon } **Long Torsion Mount** (component) | Long Torsion Bar Mount |
| ![](../assets/items/tank_wheel_base.png){ .cmd-icon } **Tank Wheel Base** | Road Wheel Disc, Idler Wheel Disc |
| ![](../assets/items/tank_drive_wheel.png){ .cmd-icon } **Road Wheel Disc** | Road Wheel, Large Road Wheel Disc, Sprocket Wheel Disc |
| ![](../assets/items/tank_big_drive_wheel.png){ .cmd-icon } **Large Road Wheel Disc** | Large Road Wheel |
| ![](../assets/items/tank_idler_wheel.png){ .cmd-icon } **Idler Wheel Disc** | Idler Wheel |
| ![](../assets/items/tank_sprocket_wheel.png){ .cmd-icon } **Sprocket Wheel Disc** | Sprocket Wheel |
| ![](../assets/items/link_element_free.png){ .cmd-icon } **Free Link Element** | Free Rigid Link |
| ![](../assets/items/link_element_limited.png){ .cmd-icon } **Limited Link Element** | Limited Rigid Link |
| ![](../assets/items/cardan_yoke_element.png){ .cmd-icon } **Cardan Yoke** | Cardan Element |
| ![](../assets/items/cardan_element.png){ .cmd-icon } **Cardan Element** | Cardan Shaft |

## Crafting chains

```mermaid
flowchart LR
    BB[Bearing Balls] --> BE[Bearing Element]
    BE --> TWB[Tank Wheel Base]
    TWB --> RWD[Road Wheel Disc]
    TWB --> IWD[Idler Wheel Disc]
    RWD --> LRWD[Large Road Wheel Disc]
    RWD --> SWD[Sprocket Wheel Disc]
    RWD -- "2× + Iron Rod" --> RW[Road Wheel]
    LRWD -- "2× + Iron Rod" --> LRW[Large Road Wheel]
    IWD -- "2× + Iron Rod" --> IW[Idler Wheel]
    SWD -- "2× + Iron Rod" --> SW[Sprocket Wheel]
```

```mermaid
flowchart LR
    BE[Bearing Element] --> TMC[Torsion Mount component]
    BE --> LTMC[Long Torsion Mount component]
    TMC -- "+ Short Torsion Bar" --> TM[Torsion Bar Mount]
    LTMC -- "+ Long Torsion Bar" --> LTM[Long Torsion Bar Mount]
    CY[Cardan Yoke] -- "2× + Shaft" --> CE[Cardan Element]
    CE -- "2× + Shaft" --> CS[Cardan Shaft]
    FLE[Free Link Element] -- "2× + Shaft" --> FRL[Free Rigid Link]
    LLE[Limited Link Element] -- "2× + Shaft" --> LRL[Limited Rigid Link]
```

## Recipes

### Basics

--8<-- "recipes/iron_rod.md"

--8<-- "recipes/bearing_balls.md"

--8<-- "recipes/bearing_element.md"

### Torsion parts

--8<-- "recipes/short_torsion_bar.md"

--8<-- "recipes/torsion_mount_component.md"

--8<-- "recipes/long_torsion_bar.md"

--8<-- "recipes/long_torsion_mount_component.md"

### Wheel discs

--8<-- "recipes/tank_wheel_base.md"

--8<-- "recipes/tank_drive_wheel.md"

--8<-- "recipes/tank_big_drive_wheel.md"

--8<-- "recipes/tank_idler_wheel.md"

--8<-- "recipes/tank_sprocket_wheel.md"

### Link elements

--8<-- "recipes/link_element_free.md"

--8<-- "recipes/link_element_limited.md"

### Cardan parts

--8<-- "recipes/cardan_yoke_element.md"

--8<-- "recipes/cardan_element.md"
