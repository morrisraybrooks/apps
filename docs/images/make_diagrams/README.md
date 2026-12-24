# Diagram scripts

These scripts draw the SVG pictures in `docs/images/`.

| Script | Draws | Needs |
|---|---|---|
| `sys_figs.py` | `system-overview.svg`, `vacuum-plumbing.svg` | plain Python 3 |
| `cup_figs.py` | `cup-footprint.svg`, `cup-side-cut.svg`, `cup-cross-cuts.svg` | Python with `numpy`, `trimesh`, `shapely` |

```bash
python sys_figs.py ../
python cup_figs.py ../../../hardware/cup ../
```

`cup_figs.py` slices the real `Shell.stl`, `Chamber.stl` and `LegCavity.stl`, so the cup
pictures match the model exactly. `LegCavity.stl` is the leg zone's air as a solid — the filled
outer shape less the shell, cut off at the skin plane — so the coloured air regions are sliced
from real geometry rather than guessed at. Blender writes it; see the v7 README.

The old one-piece cup's script and drawings were removed along with its design
files; they are recoverable from git history if ever needed.
The system pictures are drawn by hand from the pin and sensor numbers in `src/hardware/` and `src/safety/`.
