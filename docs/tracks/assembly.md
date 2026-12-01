# Assembling a Track

<div class="cmd-items"><span class="cmd-item"><span class="md-slot md-slot--output" title="Narrow Track Link"><img src="../../assets/items/track_single_narrow.png" alt="Narrow Track Link"></span>Narrow Track Link</span><span class="cmd-item"><span class="md-slot md-slot--output" title="Wide Track Link"><img src="../../assets/items/track_single_wide.png" alt="Wide Track Link"></span>Wide Track Link</span></div>

![Finished tracks](../assets/images/banner-tracks-built.webp){ .cmd-shot }

Once all mounts and wheels of one side are in place, wrap a track around them with
**Track Links**.

## Track Links

| Item | Recipe output | Track |
| --- | --- | --- |
| **Narrow Track Link** | 4 per craft | A narrow track |
| **Wide Track Link** | 1 per craft (Narrow Link + 2 Iron Sheets) | A wide track |

Each link is ½ block long, so a track needs about **two links per block** of its
perimeter. The exact number is calculated when the track is completed.

## Step by step

1. Hold a stack of Track Links (narrow **or** wide – one type per track).
2. Use them on the **Sprocket** – *"Track started. Select road wheels in order."*
3. Use them on each **road wheel**, the **idler** and any other wheel **in order**
   around the loop – *"Wheel added (n)."*
4. Use them on the **Sprocket** again to finish – *"Track assembled with N links."*
   The links are taken from your hand.

The track path is computed automatically from the selected wheels: it wraps around the
outside, sags slightly on long free spans and rides over support rollers.

To **cancel** the selection, use the links in the air or switch to another item.

## Rules

* The selection must **start at a sprocket**, and a track contains **only that one**
  sprocket.
* A sprocket can only carry **one** track.
* All wheels must **face the same way** and lie in **one track plane**.
* A wheel can belong to only one track and can be selected only once.
* At least **one suspended road wheel** must be included.
* You must hold **enough links** for the whole track.

## Error messages

| Message | What to do |
| --- | --- |
| *Start track assembly at a sprocket.* | The first click must be on a Sprocket Mount with a Sprocket Wheel. |
| *This sprocket already has a track.* | Remove the existing track first (empty hand on the sprocket). |
| *Finish or cancel the current track first.* | You started a track with another link type or in another dimension. |
| *A track can only contain its starting sprocket.* | Don't select a second sprocket. |
| *All wheels must face the same way and share one track plane.* | Line up the mounts. |
| *That wheel is already selected.* | Each wheel only once. |
| *That wheel already belongs to a track.* | Remove the other track first. |
| *The selected wheels cannot form a valid track path.* | Change the order or the positions of the wheels. |
| *Select at least one suspended drive wheel.* | Add a road wheel on a torsion mount. |
| *Need X links; only Y are available.* | Hold more links. |
| *Remove the track before removing a wheel.* | Wheels of a finished track are locked. |

## Removing a track

Use the **Sprocket Mount's** front face with an **empty hand**. The whole track is taken
apart and the links are returned. After that, wheels can be removed again.

## Recipes

=== "Narrow Track Link"

    --8<-- "recipes/track_single_narrow.md"

=== "Wide Track Link"

    --8<-- "recipes/track_single_wide.md"
