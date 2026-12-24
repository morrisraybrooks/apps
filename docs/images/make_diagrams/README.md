# Diagram scripts

These scripts draw the SVG pictures in `docs/images/`.

| Script | Draws | Needs |
|---|---|---|
| `sys_figs.py` | `system-overview.svg`, `vacuum-plumbing.svg` | plain Python 3 |
| `cup_figs_v7.py` | `cup-v7-footprint.svg`, `cup-v7-side-cut.svg`, `cup-v7-cross-cuts.svg` — the current two-part cup | Python with `numpy`, `trimesh`, `shapely` |
| `cup_figs.py` | `cup020-footprint.svg`, `cup020-side-cut.svg`, `cup020-cross-cuts.svg` — the older one-piece cup_020 | Python with `numpy`, `trimesh`, `shapely` |

```bash
python sys_figs.py ../
python cup_figs_v7.py ../../../hardware/cup/v7 ../
python cup_figs.py ../../../hardware/cup/v6 ../          # the old cup
```

`cup_figs_v7.py` slices the real `Shell.stl`, `Chamber.stl` and `LegCavity.stl`, so the cup
pictures match the model exactly. `LegCavity.stl` is the leg zone's air as a solid — the filled
outer shape less the shell, cut off at the skin plane — so the coloured air regions are sliced
from real geometry rather than guessed at. Blender writes it; see the v7 README.

`cup_figs.py` does the same for cup_020 from its `shell.stl` and `seal.stl`.
The system pictures are drawn by hand from the pin and sensor numbers in `src/hardware/` and `src/safety/`.
