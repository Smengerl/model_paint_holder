# Modular Paint Holder

## Keep the print files up to date

The files in `print/stl` and `print/png` are generated from the Fusion design `farbhalter V1` (project `modular_paint_holder`)
with the [AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository. Never edit them by hand.

**Whenever a part changes in Fusion, export again** and commit the result.

With `farbhalter V1` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc "farbhalter V1" export --out print \
    --width 800 --height 600 --visual shaded_edges --no-full
```

Expected result: 7 STL files, 7 part pictures, `without_print_face` empty:

`revell_color`, `revell_email_color`, `citadel_color`, `connector_top_cap`, `connector_bottom_cap`, `connector_level`, `connector_end`

The same export in the dialog: **Export all parts to print**, chapter *Pictures*: width 800, height 600,
visualization *Shaded, visible edges*, *Transparent background* off, assembly picture off.

Each of the seven bodies has a print bed face stored in the design (check with `fusion_export.py --doc "farbhalter V1" parts`).

`print/zsb/full.png` is **not** part of this export: the arrangement it shows is in neither `farbhalter V1` nor `Assembly`.
`--no-full` keeps it from being overwritten.

### After the export

- Look at the pictures. A pale slanted veil over a picture is a Fusion display error: close the design without saving, open it again and repeat.
- Check `git diff --stat`. If an STL changed, slice it again and update weight and print time in `README.md`.
- If a part was added, removed or renamed, update the parts tables, screws and assembly in `README.md`.
- The design contains no screws: `fusion_export.py ... bom` only lists the printed parts, check the screws against the holes.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.
