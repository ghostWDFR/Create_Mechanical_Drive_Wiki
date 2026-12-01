# Suspension Strut

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Suspension Strut"><img src="../../assets/items/suspension_strut.png" alt="Suspension Strut"></span>Suspension Strut</span></div>

<div class="cmd-infobox" markdown>

| | |
| --- | --- |
| **Type** | Spring–damper between two structures |
| **Length** | up to 5 blocks between attachment points |
| **Max joint bend** | 80° |
| **Tuning** | Spring Tuning Wrench |
| **Copy / paste** | Adjustment Wrench + Paper |

</div>

The **Suspension Strut** connects two structures with a **spring and damper** and
**absorbs impacts** between them. Mount the body of a vehicle on struts above a separate
axle or bogie sublevel and you get real, independent suspension.

![Struts on a vehicle](../assets/images/tune-strut.webp){ .cmd-shot }

## Installing

1. Hold the **Suspension Strut** and use it on the **first attachment point**.
2. Use it on the **second attachment point** to connect. A preview is shown in between.
3. The strut creates a **Suspension Strut Joint** at each end.

Rules:

* The two attachment points must be **different** and **no more than 5 blocks** apart.
* The joints cannot bend more than **80°**.
* Cancel a pending placement with the **Attack** action or by sneak-using the strut.

**Sneak-use a Wrench** on a joint to remove the strut and get the item back.

## Tuning

Use the [Spring Tuning Wrench](../tools/spring-tuning-wrench.md) on a strut joint.
Right-click the **air** to select a setting, then right-click the strut to increase it
(sneak to decrease).

| Setting | Range | Default | Step |
| --- | --- | --- | --- |
| **Spring Strength** | 0.25 – 16 | 8 | 0.25 |
| **Rest Length** | 1 – 5 blocks | length at installation | 0.25 |
| **Damping** | 0 – 12 | 1 | 0.25 |
| **Maximum Impulse** | 4 – 256 | 64 | 4 |
| **Alignment Strength** | 0.25 – 16 | 8 | 0.25 |
| **Physics Mode** | see below | Sublevel Alignment | – |
| **Reset Settings** | – | – | – |

### Physics modes

| Mode | Behaviour |
| --- | --- |
| **Sublevel Alignment** *(default)* | Aligns both attachment frames, like an Aeronautics spring. The two bodies try to keep their relative orientation. |
| **Free Axial Spring** | Applies force **only along the current strut axis**. The bodies may swing freely around the joints. |
| **Installation Axis** | Preserves the **installed relative pose** and only allows travel along the strut axis. |

*Alignment Strength* controls how hard the alignment modes hold the orientation.

## Copying settings

With an [Adjustment Wrench](../tools/adjustment-wrench.md) in **Copy** mode and an empty
**Paper** in the other hand, use a strut to save its settings onto the paper
(*Suspension Strut Settings*). Switch to **Paste** mode and use another strut while
holding that paper to apply them.

## Recipe

--8<-- "recipes/suspension_strut.md"
