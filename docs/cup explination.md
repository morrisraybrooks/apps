# Vacuum Cup Explanation

*Rewritten 2026-12-24 for the cup as it is actually built: the **two-part cup**.
Every number below is measured off the real meshes in
[`hardware/cup/stl/`](../hardware/cup/stl/), not drawn by hand. Design repo:
<https://github.com/morrisraybrooks/VacuumCup_Design>. The one-piece cup_020
this replaces has been removed; what it had that this does not yet is listed
under "Not built yet" at the bottom.*

## Overview

The cup is the **A-Contour**. It is built for vulva anatomy, and it is **two
separate parts**:

1. A horseshoe **shell** that seals on the labia majora, with the gap facing
   rearward.
2. An **interchangeable clitoral insert** that drops through a bore at the
   front apex.

Each part is its own vacuum zone, so the cup can hold steady vacuum to engorge
the vulva and work the clitoris independently at the same time — which a dome
cup or an air-pulse toy cannot do.

Because the shell is a horseshoe rather than a closed dome, the urethra, the
vaginal opening and the perineum are left **completely uncovered**.

![Two-part cup — footprint on the body](images/cup-footprint.svg)

## Why not a dome cup

- A generic dome does not match vulva anatomy.
- One chamber cannot both hold the cup on **and** target the clitoris.
- A closed design traps urine, secretions and ejaculate inside.
- A closed design blocks the urethra and the vaginal opening.
- Uniform suction cannot localise the way a mouth does.

## The three zones

### Leg zone (outer, blue)

The air inside the two legs of the horseshoe, which join over the top of the
bore.

| | |
|---|---|
| Air volume | **330.2 cm³** (measured from `LegCavity.stl`) |
| Leg centres | **76 mm** apart |
| Job | holds the cup on, and engorges the labia |
| Pressure | 30–50 mmHg steady, never past the controller's 75 mmHg cap |
| Valves | SOL1 vacuum / SOL2 vent; AVL sensor, ADC channel 0 |

### Clitoral zone (inner, orange)

Whichever insert is fitted. Both share one bore, one seat and one collar, so
swapping is a lift-out, not a rebuild.

| Insert | Outside | Interior air | Material |
|---|---|---|---|
| `Chamber` — glans form: shaft, sulcus, corona ring, tapered tip | 38 × 38 × 75.75 mm | **30.2 cm³** | 20.3 cm³ |
| `Cylinder` — plain tube, domed top | 30 × 30 × 61.75 mm | **16.0 cm³** | 12.8 cm³ |

Bore **25.4 mm**, collar 27 mm, corona ring 38 mm.

| | |
|---|---|
| Pressure | 0–75 mmHg, controller hard cap 75 mmHg |
| Valves | SOL4 vacuum / SOL5 vent; clitoral sensor, ADC channel 2 |
| Modes | steady vacuum to engorge, or air pulses at 5–13 Hz |

### Open channel (green)

The gap between the legs, with no plastic over it at all.

| | |
|---|---|
| Clear width, middle | **15.5 mm** |
| Rear mouth | **32.4 mm** |
| Narrowest, near the apex | **10.2 mm** |
| Rear gap, band to band | 47.6 mm |

No vacuum here. The urethra and the vaginal opening stay out of the suction,
fluid drains straight out, and an insertable toy can be used while the cup is
running.

> The two rear figures measure different things. **47.6 mm** is band-to-band
> between the swept leg paths and ignores the tip bulge; **32.4 mm** is the
> real opening measured on a slice through the mesh.

![Side cuts: along a leg, and on the middle line](images/cup-side-cut.svg)

![Cuts across the legs and through the insert](images/cup-cross-cuts.svg)

## Where it sits on the body

![The cup in clear acrylic, standing on the anatomy](images/cup-on-anatomy.png)

The bore sits over the clitoral glans, the legs run down the labial folds
outside the vestibular bulbs, and the open channel runs clear of the urethra
and the vaginal opening. More in the [main docs page](README.md#where-it-sits-on-the-body).

## Physical specifications

| Parameter | Value | Notes |
|---|---|---|
| Shell, outside | **120.16 × 147.4 × 55.84 mm** | width × length × height |
| Shell wall | 3.5 mm | 6 mm over the top |
| Shell material | 99.5 cm³ | |
| Leg zone air | 330.2 cm³ | |
| Clitoral insert | 30.2 cm³ (corona) or 16.0 cm³ (plain) | interchangeable |
| Rim seal gap | mean 1.83 mm, worst 6.23 mm | against the `anatomy.py` tissue model |
| Ports | **none yet** | see [`PORTS.md`](../hardware/cup/PORTS.md) |
| Pressure rating | 100 mmHg absolute max; bench-test the empty shell to 200 mmHg, never on skin | deep vacuum damages tissue |

Every mesh is checked watertight with zero non-manifold edges on each build.

## Materials

- **Shell and inserts**: clear acrylic in the renders. For a real one, medical
  polycarbonate or Tritan copolyester — see-through matters for placement.
- **Compliance targets**: ISO 10993 biocompatible materials, ISO 80369-7 Luer
  connections.

## Key differentiator: active engorgement

Commercial air-pulse toys (Womanizer, Satisfyer, LELO) only give an oscillating
pressure wave. The A-Contour can hold **sustained vacuum for engorgement**:

1. Engorge the clitoris *before* stimulation starts.
2. Keep it engorged throughout, from the leg zone.
3. Reach orgasm faster from full erection.
4. Expose more of the clitoris's nerve endings.
5. Work regardless of the user's starting arousal.

## Open-channel benefits

1. Insertable toys usable while vacuum is on.
2. Urethral play possible during vacuum.
3. Lubrication, urine and ejaculate drain out instead of into the vacuum lines.
4. The hoses stay dry, so cleanup is easy.

## Anti-detachment

The AVL sensor watches leg-zone pressure. If it rises — the cup is working
loose — the controller opens SOL1 for more vacuum, never past 75 mmHg.

## Safety

- **Undercut.** The corona ring (38 mm) is wider than the collar (27 mm). Vent
  **both** zones before removing, let the swelling go down, and never pull the
  cup off under vacuum.
- **Depth.** How far tissue is drawn in depends on vacuum and time. Start low
  and short.
- See [cup cleaning & entrapment safety](cup-cleaning-and-entrapment-safety.md)
  and [clitoral chamber sizing research](clitoral-chamber-sizing-research.md).

## Not built yet

Three things the old cup_020 had on paper and this one does not have in the
model. The first is the blocker: **without ports the cup holds no vacuum at
all.**

1. **Two ports**, one per zone. Specified in [`PORTS.md`](../hardware/cup/PORTS.md).
2. **Manual vent flaps.** Deferred deliberately.
3. **A moulded silicone seal lip.** The rim is rigid as modelled, which is why
   the measured seal gap reaches 6.23 mm at its worst.

## Related files

- [`hardware/cup/`](../hardware/cup/) — meshes, parameters, scripts, renders, overlays
- `hardware/cup/scripts/vacuum_cup.py` — the model that builds the cup
- `hardware/cup/scripts/anatomy.py` — the soft-tissue reference the seal gap is measured against
- `docs/images/make_diagrams/` — the scripts that draw the diagrams above
