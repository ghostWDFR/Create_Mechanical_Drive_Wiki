# Compatibility

## Required mods

| Mod | Version | Role |
| --- | --- | --- |
| NeoForge | ≥ 21.1.230 | Loader |
| Create | ≥ 6.0.10 | Kinetics, items, value settings, goggles |
| Ponder | ≥ 1.0.82 | Tutorials |
| Sable | ≥ 2.0.0 | Physics sublevels |
| Simulated | ≥ 1.3.0 | Recipe parts, Aeronautics physics |
| Offroad | ≥ 1.3.0 | Tires and wheel physics |

## Offroad

* Mechanical Drive wheel mounts use **Offroad tires** and add four
  [tire variants](../wheels/tires.md) of their own.
* Offroad's own **Wheel Mount** gains Mechanical Drive features:
    * suspension tuning with the [Screwdriver](../tools/screwdriver.md),
    * wheel offsets and copy / paste with the [Adjustment Wrench](../tools/adjustment-wrench.md),
    * a [Shaft Rotation Indicator](../utilities/shaft-rotation-indicator.md) can be
      installed as a wheel preview.
* One wheel mount model is a modified version of Offroad's wheel mount model, used with
  the permission of Offroad's developer. Its textures are loaded from Offroad at runtime.

## Create

* All kinetic blocks are normal Create kinetic blocks – they work with goggles,
  wrenches, schematics, contraptions and stress networks.
* The **Schematicannon** prints vehicles fully assembled – tires on wheel mounts,
  wheels and support rollers on track mounts, complete tracks, Stirling heater
  covers, and connections: Cardan Shafts, Rigid Links, Suspension Struts and Drive
  Chains, also from rotated or mirrored schematics. It charges every one of those
  items (including all track links and chains), so a printed vehicle costs the same
  as one built by hand. A printed connection links up by itself once both of its
  ends are printed; connections between two separate Sable sub-levels can't be
  printed.
* The **Engine** is a **Display Link** source (*Engine Status*).
* The **Service Tank** links ordinary Create **Fluid Tanks**.
* Create's **Hand Crank** is an ingredient of the inline Hand Crank, but cannot be used
  as one of its neighbouring connections.

## Sable

Mechanical Drive registers all its moving parts as Sable sublevel actors: wheel mounts,
torsion mounts, tracks, jacks, chains, cardan shafts, rigid links and struts read and
apply forces on the physics body they belong to and can connect different bodies.

## Optional

| Mod | Integration |
| --- | --- |
| JEI / EMI | Recipes are standard crafting / Mechanical Crafting / stonecutting recipes and show up automatically. |
| *Tracks* addon | When present, its suspension key and wheel mounts bridge into Mechanical Drive's offset and tuning system. |

## Third-party assets

Mechanical Drive does **not** redistribute textures from Create, Create: Aeronautics,
Simulated, Offroad or Sable. Some models reference those mods' resource locations, which
are resolved at runtime from the installed mods.
