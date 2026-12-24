# V-Contour Dual-Therapy System

An automated vacuum stimulation device: a Qt application on a Raspberry Pi 4
driving pumps, solenoids and pressure sensors to apply controlled vacuum to a
two-chamber cup.

📖 **[Full documentation →](https://morrisraybrooks.github.io/apps/V-Contour_System_Documentation.html)**
 · [docs/README.md](docs/README.md) · [how it works.md](<how it works.md>)

![System overview](docs/images/system-overview.svg)

## What makes it different

Commercial air-pulse toys produce oscillating pressure only — they cannot hold
a sustained vacuum, so they wait on natural arousal. This system separates the
two jobs across two independently controlled chambers:

| Chamber | Valves | What it does |
|---|---|---|
| **Outer A-seal (legs)** | SOL1 / SOL2 | Sustained vacuum, 30–50 mmHg, to engorge the vulva and labia |
| **Clitoral chamber (apex)** | SOL4 / SOL5 | Sustained vacuum **or** air-pulse at 5–13 Hz |

## The cups

### cup_020 — current — [`hardware/cup/v6/`](hardware/cup/v6/)

One piece: a clear Tritan shell with the silicone seal lip and both vent flaps
moulded on, two ports, glans-and-shaft clitoral chamber, open drain channel
between the legs. This is the cup the controller is specified against.

![cup_020](hardware/cup/v6/renders/render_hero.png)

### Two-part cup v7 — in development — [`hardware/cup/v7/`](hardware/cup/v7/)

A separate shell and an **interchangeable** clitoral insert sharing one bore,
seat and collar, so the clitoral part can be swapped without remaking the
shell. Adds a rim height curve, so the sealing rim can leave the flat plane and
follow the body, and a soft-tissue reference that measures the gap under the
rim on every rebuild.

| Hero | Corona insert | Clear |
|---|---|---|
| ![v7](hardware/cup/v7/renders/render_hero.png) | ![glans](hardware/cup/v7/renders/render_glans.png) | ![clear](hardware/cup/v7/renders/render_clear.png) |

**Not ready to use: neither zone has a port yet, so it holds no vacuum.**
See [`hardware/cup/v7/PORTS.md`](hardware/cup/v7/PORTS.md).
Design repo: <https://github.com/morrisraybrooks/VacuumCup_Design>

## Layout

| Path | What is in it |
|---|---|
| `src/` | Qt application and controller code |
| `hardware/cup/` | Cup design files, v6 and v7 |
| `docs/` | System documentation, research notes, parts list, safety |
| `tests/`, `Testing/` | Test suites |
| `packaging/`, `cmake/`, `scripts/` | Build and packaging |

## Build

```bash
cmake -S . -B build && cmake --build build -j
```

Qt on Raspberry Pi 4, GPIO through libgpiod v2.2.1.
See [`docs/PI4_SETUP.md`](docs/PI4_SETUP.md) and
[`docs/BUILD_STATUS.md`](docs/BUILD_STATUS.md).

## Safety

The controller caps vacuum at 75 mmHg and has an E-stop that vents both
chambers. Read [`docs/cup-cleaning-and-entrapment-safety.md`](<docs/cup-cleaning-and-entrapment-safety.md>)
before use — particularly the rule that **both chambers must be vented before
the cup is removed**, because the corona is wider than the shaft.

[![License](https://img.shields.io/badge/license-see%20LICENSE-blue)](LICENSE)
