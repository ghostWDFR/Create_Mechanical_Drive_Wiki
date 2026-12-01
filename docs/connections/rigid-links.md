# Rigid Links

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Rigid Link Joint"><img src="../../assets/items/rigid_link_joint.png" alt="Rigid Link Joint"></span>Rigid Link Joint</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Free Rigid Link"><img src="../../assets/items/rigid_link.png" alt="Free Rigid Link"></span>Free Rigid Link</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Limited Rigid Link"><img src="../../assets/items/rigid_link_limited.png" alt="Limited Rigid Link"></span>Limited Rigid Link</span></div>

<div class="cmd-infobox" markdown>

![Rigid Links](../assets/images/rigid-links.webp)

| | Free | Limited |
| --- | --- | --- |
| **Keeps distance** | Yes | Yes |
| **Constrains rotation** | No | Planar hinge |
| **Links per joint** | 2 | 1 |
| **Max centre distance** | 10 blocks | 10 blocks |
| **Breaks at** | ±1 block, 45° behind face | ±1 block, 1 block out of plane, 45° axis tilt |
| **Ponder** | 4 scenes | 4 scenes |

</div>

**Rigid Links** are solid rods between two **Rigid Link Joints**. They do not transmit
rotation – they hold structures together. Use them as tie rods, towbars, trailer
couplings or the arms of a multi-link suspension.

## Rigid Link Joint

* Place each **Joint** on a **solid mounting block**. A Joint cannot use another Joint
  as its support.
* Joint centres may be **adjacent** or up to **10 blocks** apart.
* **Sneak-use a Wrench** on a Joint to remove it. Any attached links come loose and can
  be collected.

## Free Rigid Link

1. Use the **Free Rigid Link** on the first Joint to select it.
2. Use it on the second Joint to complete the link. The item is consumed only when a
   valid link is created.

* The Free Link holds the **distance** between the Joint centres.
* It does **not** align their axes or lock them into a plane – the connected structures
  may **rotate freely** relative to the link.
* One Joint can carry up to **two** Free Links.

### Breaking

* If the distance changes by **1 block or more**, the link breaks.
* If the rod is forced more than **45° behind** either Joint's mounting face, the link
  breaks.
* After a break both Joints stay in place and the link item drops so you can reuse it.

## Limited Rigid Link

A **Limited Rigid Link** adds a **planar hinge** constraint that resists sideways
twisting.

* Both Joint axes must be **parallel**, and the line between their centres must be
  **perpendicular** to those axes. Invalid geometry is rejected.
* It preserves its **length**, keeps both hinge axes **parallel** and prevents the rod
  from leaving their shared **plane**.
* It is **not** welded – rotation around the common Joint axis remains free.
* A Joint accepts only **one** Limited Link and cannot mix it with Free Links.

### Breaking

* Moving either end **1 block out of the shared plane** breaks it.
* A **length change of 1 block** or more breaks it.
* The hinge axes may tilt slightly; if they diverge by more than **45°**, it breaks.
* After a break both Joints stay in place; the link can be picked up and used again.

## On moving sublevels

Both link types can connect Joints carried by **two different moving Sable sublevels**,
or a sublevel and a Joint anchored in the normal world. The link follows the live
positions of both Joints every tick.

## Recipes

=== "Rigid Link Joint"

    --8<-- "recipes/rigid_link_joint.md"

=== "Free Rigid Link"

    --8<-- "recipes/rigid_link.md"

=== "Limited Rigid Link"

    --8<-- "recipes/rigid_link_limited.md"
