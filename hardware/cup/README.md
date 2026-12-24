# The Cup — two parts: shell + interchangeable clitoral insert

A horseshoe **shell** that seals on the labia majora, and an **interchangeable
clitoral insert** that drops through a bore at the front apex. Two separate
vacuum zones.

This is **the** cup design. It replaces the one-piece cup_020 (the old `v6`),
which has been removed from the repository. Three things cup_020 had and this
one does not yet: two ports, the vent flaps and the moulded silicone seal lip.
What they were is recorded in [`PORTS.md`](PORTS.md).

![The two-part cup in clear acrylic, with the corona insert](renders/clear_corona/1_hero.png)

| Top | Side | Underside |
|---|---|---|
| ![Top](renders/clear_corona/4_top.png) | ![Side](renders/clear_corona/5_side.png) | ![Underside](renders/clear_corona/6_underside.png) |

| Three-quarter | Section | Cut across the legs |
|---|---|---|
| ![Three-quarter](renders/clear_corona/2_three_q.png) | ![Section](renders/clear_corona/8_section.png) | ![Across the legs](renders/clear_corona/9_across_legs.png) |

## On the body

![The cup in clear acrylic, standing on the anatomy](renders/on_anatomy/clear_on_anatomy.png)

| Shell on its own | Tilted |
|---|---|
| ![Shell only](renders/on_anatomy/clear_shell_only.png) | ![Tilted](renders/on_anatomy/clear_on_anatomy_tilt.png) |

The anatomy is a textured plane in the scene at the skin plane, so the acrylic
really refracts it. The glass is lightly tinted so that thickness reads: clear
acrylic rendered against a picture has no visible edges at all. Scale 5.20 px/mm, set by laying the cup's 124 mm
apex-to-tip length between the clitoral glans and the posterior commissure.
Flat measured overlays, and the size ladder that fixed that scale, are in
[`overlays/`](overlays/). The background illustration is watermarked
*3D Anatomy Studio* and is not our artwork; it is design reference.

Design repository: **https://github.com/morrisraybrooks/VacuumCup_Design**

## What is different from the old one-piece cup

- **Two parts, not one.** The shell and the clitoral insert are separate solids.
- **Interchangeable inserts.** Both are built every time and share one bore,
  seat and collar, so swapping is a visibility toggle, not a rebuild:
  - `Cylinder` — plain tube, domed top.
  - `Chamber` — glans form: shaft, sulcus, corona ring, tapered tip.
- **Rim height curve.** The sealing rim no longer has to lie in a flat plane.
  It can drop at the rear and rise at the apex to follow the body.
- **A seal measurement.** `anatomy.py` builds a soft-tissue reference and the
  sidebar reports the gap under the rim on every rebuild.
- **Explicit vertex maths.** Both parts are swept or revolved from computed
  vertex lists and checked for non-manifold edges on every build.

## Numbers

| | |
|---|---|
| Shell | 120.2 × 147.4 × 55.8 mm (4.73 × 5.80 × 2.20 in), 99.5 cm³ of material |
| Corona chamber insert | 38.0 × 38.0 × 75.8 mm, 20.3 cm³ |
| Plain cylinder insert | 30.0 × 30.0 × 61.8 mm, 12.8 cm³ |
| Rear gap between leg tips | 47.6 mm (1.88 in) at 11° leg swing |
| Shell wall | 3.5 mm |
| Bore / seat | 25.4 mm outside, 20.0 mm clear bore |
| Corona | 38 mm at the ring, 30 mm shaft, ridge at 0.22 of the height |
| Watertight | Shell, Cylinder and Chamber all pass, 0 non-manifold edges |
| Leg zone air volume | 330.2 cm³, both legs connected |
| Open channel | 15.5 mm wide at the middle, 32.4 mm at the rear mouth |
| Corona chamber interior | 30.2 cm³ |
| Plain cylinder interior | 16.0 cm³ |

## Outstanding work

Things the old one-piece cup had that this one does not yet:

- **No ports yet.** Both zones need a port and a hose. Nothing is modelled, so
  the cup holds no vacuum at all as it stands. See **[`PORTS.md`](PORTS.md)**
  for the sizes it has to meet and the candidate positions — including the
  awkward one, that the clitoral insert is meant to slide and turn and a hose
  attached to it fights that.
- **No vents or flaps.**
- **No silicone seal.** Rigid rim only; v6 has a moulded silicone lip.
- **No skin-safety edge check** of the kind the old cup carried.
- **Seal gap is poor at the default flat rim**: mean 1.83 mm, worst 6.23 mm,
  with the rim off the tissue along 72% of its length. The rim height curve
  brings that to mean 0.71 mm and 28% but is left at zero by default.
- **The tissue reference is invented.** Its dimensions are assumptions, not
  measurements, so the seal figure is a comparison tool, not an absolute.

## Files

| File | What it is |
|---|---|
| `two_part_cup.blend` | Blender scene with the "Vacuum Cup" sidebar |
| `scripts/vacuum_cup.py` | Geometry engine: shell, both inserts, collar, bore |
| `scripts/vacuum_cup_panel.py` | Sidebar add-on: sliders, insert selector, readout |
| `scripts/anatomy.py` | Soft-tissue reference used for the seal measurement |
| `stl/Shell.stl` | Horseshoe shell |
| `stl/Chamber.stl` | Corona chamber insert |
| `stl/Cylinder.stl` | Plain cylinder insert |
| `PORTS.md` | What the two vacuum ports need, and where they could go |
| `params.json` | Every parameter for this build |
| `stats.json` | Sizes, volumes and watertight flags, measured |
| `renders/` | Grey, clear-acrylic and tissue-fit renders |

Coordinates are in mm: X = width, Y = leg ends (−) to apex (+), Z = up.
The sealing rim lies at Z = 0.

## Rebuild

Needs Blender 5.x. Nothing else.

```bash
blender -b -y two_part_cup.blend -P scripts/vacuum_cup.py
blender -b -y two_part_cup.blend -P scripts/vacuum_cup.py -- --stl out/
```

Or open `two_part_cup.blend`, press **N** in the 3D view and use the
**Vacuum Cup** tab. The scripts are embedded in the file and auto-run.


## Renders

Clear acrylic, Cycles, the same nine views of each insert, so the two can be
compared directly. This is what interchangeable means in practice: the same
shell, the same bore, seat and collar, a different clitoral part.

| | Corona chamber | Plain cylinder |
|---|---|---|
| Hero | ![](renders/clear_corona/1_hero.png) | ![](renders/clear_cylinder/1_hero.png) |
| Side | ![](renders/clear_corona/5_side.png) | ![](renders/clear_cylinder/5_side.png) |
| Section | ![](renders/clear_corona/8_section.png) | ![](renders/clear_cylinder/8_section.png) |

The rest of the views — three-quarter, rear, top, underside, cutaway and a cut
across the legs — are in `renders/clear_corona/` and `renders/clear_cylinder/`.

## Drawings

`docs/images/cup-*.svg` in this repo are sliced from `stl/Shell.stl`,
`stl/Chamber.stl` and `stl/LegCavity.stl` by
`docs/images/make_diagrams/cup_figs.py`, so they match the model exactly
rather than being drawn by hand.

`stl/LegCavity.stl` is **not a part**: it is the leg zone's air as a solid (the
filled outer shape less the shell, cut off at the skin plane). It is what the
330.2 cm³ figure is measured from, and what the coloured air regions in the
drawings are sliced from. Blender writes it with the script in `scripts/`.

## Known bug fixed here

`stl/Cylinder.stl` was published as an **empty 84-byte file**. A hidden object
cannot be selected for export, and clearing only `hide_set()` leaves
`hide_viewport` set, so the exporter wrote nothing and said nothing. The sidebar
export in `scripts/vacuum_cup_panel.py` now clears both and warns if a written
file comes out under 1 KB.
