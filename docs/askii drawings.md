# System Drawings

Pictures of the whole V-Contour system and the cup as built: the **two-part cup**.
The cup pictures are sliced from the real `Shell.stl`, `Chamber.stl` and
`LegCavity.stl`, so the shapes, the sizes and the coloured air regions are the
model's own, not drawn by hand. To redraw them, run the scripts in
[`images/make_diagrams/`](images/make_diagrams/).

The one-piece cup_020 this replaces has been removed from the repository, and
its drawings with it.

## 1. Whole system

![V-Contour system overview](images/system-overview.svg)

The Raspberry Pi runs the Qt app and talks to everything through its pins: two kinds of drivers (pump, valves),
an ADC for the three pressure sensors, a scale amp for the fluid catcher, I²C body sensors and two TENS drivers.

> **Pin clashes fixed (2026-11-16):** the urethral TENS fault moved from GPIO 21 (the e-stop button) to GPIO 4, and the
> HX711 clock moved from GPIO 19 (the urethral TENS enable) to GPIO 14. Every pin now has one job — see the pin table in
> the [README](README.md#gpio-pin-assignments).
>
> **Still not working in the code:** the TENS pins are never claimed from the GPIO chip, the HX711 scale uses stub
> functions, and "PWM" is only on/off (above or below 50 %).

## 2. Vacuum plumbing

![Vacuum plumbing](images/vacuum-plumbing.svg)

One pump fills a vacuum tank. From the tank, two separate lines go to the cup — one for the clitoral chamber
(SOL4 vacuum, SOL5 vent) and one for the leg chamber (SOL1 vacuum, SOL2 vent). Each line has its own pressure sensor.
SOL3 vents the tank.

## 3. The cup from above

![Two-part cup — footprint on the body](images/cup-footprint.svg)

## 4. Side cut through the middle

![Side cuts: along a leg, and on the middle line](images/cup-side-cut.svg)

## 5. Cuts across the cup

![Cuts across the legs and through the insert](images/cup-cross-cuts.svg)

## 6. The cup on the body

![The cup in clear acrylic, standing on the anatomy](images/cup-on-anatomy.png)

Rendered in clear acrylic standing on an anatomy illustration, so the tissue is
seen through the cup. The flat measured version, with the leg centres and the
open channel marked, is below.

![The cup's footprint measured against the anatomy](images/cup-fit-outline.jpg)

The background illustration is watermarked *3D Anatomy Studio* and is not our
artwork; it is used as design reference. See
[the main docs page](README.md#where-it-sits-on-the-body) for what this does and
does not show.

<details>
<summary>Old ASCII drawing (kept for reference)</summary>

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DUAL-CHAMBER VACUUM SYSTEM                               │
│                                                                             │
│   ┌─────────┐    ┌─────────┐                                                │
│   │ DC Pump │───►│  TANK   │◄─── Sensor 2 (Tank)                            │
│   │ (PWM)   │    │         │                                                │
│   └─────────┘    └────┬────┘                                                │
│                       │                                                     │
│              ┌────────┴────────┐                                            │
│              │                 │                                            │
│          [SOL3]            ┌───┴───┐                                        │
│          Tank              │       │                                        │
│          Vent          [SOL1]   [SOL4]                                      │
│              ▼         Outer    Clitoral                                    │
│          ┌─────┐           │       │                                        │
│          │ ATM │           ▼       ▼                                        │
│          └─────┘   ┌───────────────────────┐                                │
│                    │     V-CONTOUR CUP     │                                │
│                    │   OUTER V-CHAMBER   ◄─┼─── Sensor 1 (AVL)              │
│                    │                       │                                │
│                    │      ┌─────────┐      │                                │
│                    │      │CLITORAL │◄─────┼─── Sensor 3 (Clitoral)         │
│                    │      │CYLINDER │◄─────┼───┐                            │
│                    │      └┬───────┬┘      │   │                            │
│                    │       │ OPEN  │       │  [SOL5]                        │
│                    │       │CHANNEL│       │  Clitoral                      │
│                    │       │  FOR  │       │  Vent                          │
│                    │       │ DRAIN │       │     │                          │
│                    │       │   │   │       │     ▼                          │
│                    │       │   │   │       │  ┌─────┐                       │
│                    │       │   │   │       │  │ ATM │                       │
│                    │       │   │   │       │  └─────┘                       │
│                    │       │   ▼   │       │                                │
│                    └───────┘       └───────┘                                │
│                        ▲                                                    │
│                        │   ┌─────┐                                          │
│                    [SOL2]──│ ATM │───►                                      │
│                    Outer   └─────┘                                          │
│                    Vent                                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

</details>
