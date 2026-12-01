# Tracks

![Tracked vehicles](../assets/images/banner-tracked-vehicles.webp){ .cmd-shot }

Mechanical Drive lets you build **tracked running gear** the way real tanks do it: a
driven **sprocket** at one end, an **idler** at the other, suspended **road wheels**
on torsion bars in between, optional **support rollers** on top – and a track made of
individual **links** wrapped around all of them.

```mermaid
flowchart LR
    A[Engine] --> B[Tank Transmission<br/>Distributor + Steering]
    B -- left output --> C[Sprocket Mount L]
    B -- right output --> D[Sprocket Mount R]
    C --> E[Left track<br/>road wheels · idler · rollers]
    D --> F[Right track<br/>road wheels · idler · rollers]
```

<div class="grid cards" markdown>

-   ![Sprocket and idler](../assets/images/track-sprocket-idler.webp)

    **[Mounts and Wheels](running-gear.md)** — every part of the running gear and
    how to fit it.

-   ![Built tracks](../assets/images/banner-tracks-built.webp)

    **[Assembling a Track](assembly.md)** — wrapping links around the wheels, rules
    and error messages.

-   ![Tuning](../assets/images/tune-tracks.webp)

    **[Tuning Tracked Suspension](tuning.md)** — spring strength, rest angle, damping
    and presets on paper.

</div>
