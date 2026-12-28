# Modular Paint Holder

## Where the files come from

| Files | Source |
| ----- | ------ |
| `print/stl`, `print/png` | Fusion design `farbhalter V1`, [AutoExporter](#exporting-the-print-files) |
| `print/zsb/full.png`, `print/rendering` | Fusion design `Assembly`, [AutoExporter](#exporting-the-pictures-of-the-assembly) |
| `print/assembly.gif` | Fusion design `Assembly`, storyboard `Montage` in the workspace *Animation*, [video](#assembly-animation) |
| `print/fusion_export.f3z` | Fusion designs `Assembly` and `farbhalter V1`, [archive](#fusion-archive) |
| `print/example_*.jpg` | photos |

Both designs are in the Fusion project `modular_paint_holder`. The files are generated with the
[AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository. Never edit them by hand.
**Whenever a part changes in Fusion, do both exports again** and commit the result.

## Exporting the print files

With `farbhalter V1` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc "farbhalter V1" export --out print \
    --width 800 --height 600 --visual shaded_edges --no-full
```

Expected result: 7 STL files, 7 part pictures, `without_print_face` empty:

`revell_color`, `revell_email_color`, `citadel_color`, `connector_top_cap`, `connector_bottom_cap`, `connector_level`, `connector_end`

`--no-full` keeps `print/zsb/full.png` from being overwritten.

### Settings in `farbhalter V1`

- Each of the seven bodies has a print bed face and the material `PETG`. A new material also resets the colour.
- Nearly all dimensions are in the first sketch `Skizze2`: `d68` and `d103` are the core holes for M3 (2.53 mm), `d69` and `d104` the
  distance to the 3.6 mm clearance holes (0.535 mm). Change them together, so that the clearance holes stay at 3.6 mm.
- `Durchgang_connector_level`: 3.3 mm clearance holes for the M3x25 screws that go through to `connector_end`.
- `Kragen_connector_bottom_cap`: collar of 5.6 mm around the clearance hole (1.0 mm wall). The holders start 3.6 mm from its axis.

## Exporting the pictures of the assembly

`Assembly` contains the example from `README.md` (2x3 holders with a 1x3 step). Its printed parts are derived from
`farbhalter V1`: after a change there, save it, then get the latest version in `Assembly`. With `Assembly` open and active, show
the view `iso`, then run:

```bash
../fusion-exporter/fusion_export.py --doc Assembly export --out print \
    --no-stl --no-png --no-zsb --width 800 --height 600 --visual shaded_edges \
    --render-width 842 --render-height 632
```

Expected result: `print/zsb/full.png` and the renderings `iso`, `empty`, `below`.

### Settings in `Assembly`

- The design type is *Hybrid*: a pure assembly cannot contain the derived parts.
- Excluded from print: screws and paints. The paints are simplified: diameters from the pockets of the holders, heights and shapes
  from the photos. None of them is measured.
- The upper holders sit 19 mm higher: their inner shoulder rests on the posts of `connector_level`.
- Named views (`fusion_export.py --doc Assembly views`): `iso`, `empty` and `below` (both without paints).

## Assembly animation

`print/assembly.gif` is the storyboard `Montage` of the design `Assembly` (24 s, 800 x 600), published as a video and converted to GIF.
It follows the assembly steps in `README.md`: if a step changes there, change the storyboard too.

1. Open `Assembly`, switch to the workspace *Animation* and activate the storyboard `Montage`.
2. Switch view recording **on** (*View*), otherwise the video ignores the camera moves. While it is on, do not zoom, pan or
   orbit: each move is recorded.
3. *Publish > Publish Video*: current storyboard, 800 x 600. Save as MP4 on the computer, outside this repository.
4. Convert it from the root of this repository, with the path of the video instead of `holder.mp4`:

   ```bash
   ffmpeg -y -i holder.mp4 -vf "fps=10,split[a][b];[a]palettegen=max_colors=64:stats_mode=full[p];[b][p]paletteuse=dither=none:diff_mode=rectangle" -loop 0 print/assembly.gif
   ```

5. Close the design without saving.

## After the export

- Look at the pictures, then check `git diff --stat`. A pale slanted veil over a picture is a Fusion display error:
  close the design without saving, open it again and repeat.
- If an STL changed, slice it again and update weight and print time in `README.md`.
- If a part was added, removed or renamed, update the parts tables, screws and assembly in `README.md`.
- Compare the example in `README.md` with `fusion_export.py --doc Assembly bom` (16 x M3x16, 2 x M3x20, 4 x M3x25).
- The designs are kept read-only (limit of 10 editable documents). If you unlock one for a change, save and lock it again.

## Fusion archive

`print/fusion_export.f3z` is the complete design `Assembly` including the linked design `farbhalter V1` and the storyboard. Save the design first, wait until the
upload is finished, then *File > Export*, type *f3z*, on the computer. Do not switch to another design until the file is there.
