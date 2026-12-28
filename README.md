
# Modular Paint Holder for Revell and Citadel Paints

[![3D Printing](https://img.shields.io/badge/3D_printing-STL-green)](#)
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue)](http://creativecommons.org/licenses/by-sa/4.0/)

<img src="./print/example_2.jpg" alt="Modular paint holder filled with Revell and Citadel paints" width="560" />

A universal, modular design to create a customizable holder for all your model paints from common manufacturers such as Revell and Citadel.

## Table of Contents
- [Overview](#overview)
- [3D Printed Parts](#3d-printed-parts)
- [Standard Hardware](#standard-hardware)
- [Assembly](#assembly)
- [Development](#development)
- [License](#license)
- [Authors](#authors)


## Overview

- Can be expanded as needed
- Consists of modules that can be combined freely
- Pre-made modules for common paint types such as Revell, Revell Email Color, or Citadel Color
- Paints can be arranged in multiple levels
- Stable construction through screw connections


![Example rack: two by three holders with a step of three holders behind them](./print/rendering/iso.png)

| Modules and screws | Filled with paints | A larger rack |
| ------------------ | ------------------ | ------------- |
| <img src="./print/example_1.jpg" width="320" alt="Modules and screws before assembly"> | <img src="./print/example_2.jpg" width="320" alt="Small holder filled with paints"> | <img src="./print/example_3.jpg" width="320" alt="A larger three-by-six rack"> |


## 3D Printed Parts 

Refer to the `print/stl/` and `print/png/` folders for all printable parts and preview images.

| Filename | Thumbnail | Notes |
| -------- | --------  | ----- | 
| `./print/stl/revell_color.stl`          | <img src="./print/png/revell_color.png" alt="Revell color holder" width="300"/> | Revell Color |
| `./print/stl/revell_email_color.stl`          | <img src="./print/png/revell_email_color.png" alt="Revell Email Color holder" width="300"/> | Revell Email Color |
| `./print/stl/citadel_color.stl`          | <img src="./print/png/citadel_color.png" alt="Citadel color holder" width="300"/> | Citadel Color |
| `./print/stl/connector_bottom_cap.stl`          | <img src="./print/png/connector_bottom_cap.png" alt="Bottom part of connector for 4 colors" width="300"/> | Bottom part of connector for 4 paints (one M3×20mm screw into the 4-paint top cap)|
| `./print/stl/connector_top_cap.stl`          | <img src="./print/png/connector_top_cap.png" alt="Top part of connector for 4 colors" width="300"/> | Top part of connector for 4 paints |
| `./print/stl/connector_level.stl`          | <img src="./print/png/connector_level.png" alt="Connector to mount colors in different levels" width="300"/> | Connector to mount paints in different levels (M3×16mm screws into the lower holders, M3×25mm screws into a two-paint top cap on the upper holders)|
| `./print/stl/connector_end.stl`          | <img src="./print/png/connector_end.png" alt="Two color top cap" width="300"/> | Two paint top cap (fix with M3×16mm screws) |

### Printing Settings

- Connectors should be printed with the flat top (if present) facing down
- Paint holders: 2 perimeters and at most 20% infill (no infill works too) to save filament
- 100% infill recommended for connectors
- Print the connectors together: one of each on one plate takes 23 min instead of 59 min one by one
- Supports are only needed for the paint holders at the 1mm deep recesses on the underside where the flat side of the caps sits

### Print time and material

**Slicer settings:** Bambu Studio, printer Bambu Lab H2D 0.4 mm nozzle, process *0.20mm Standard @BBL H2D* (2 walls, 5 top / 3 bottom layers), textured PEI plate, one part per plate. PETG. Holders: 20 % grid infill with supports (tree, auto). Connectors: 100 % infill (zig-zag), no supports.

The STL files are already turned into print orientation: load them as they are (the picture shows each part on the bed). Times and weights are slicer estimates, not measured prints.

**Per piece (quantity depends on your layout)**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `revell_color.stl` | <img src="print/png/revell_color.png" width="200"/> | 1 | as loaded, enable supports | 47 min | 16 g |
| `revell_email_color.stl` | <img src="print/png/revell_email_color.png" width="200"/> | 1 | as loaded, enable supports | 47 min | 14 g |
| `citadel_color.stl` | <img src="print/png/citadel_color.png" width="200"/> | 1 | as loaded, enable supports | 50 min | 12 g |
| `connector_top_cap.stl` | <img src="print/png/connector_top_cap.png" width="200"/> | 1 | as loaded | 16 min | 1.3 g |
| `connector_bottom_cap.stl` | <img src="print/png/connector_bottom_cap.png" width="200"/> | 1 | as loaded | 16 min | 1.1 g |
| `connector_level.stl` | <img src="print/png/connector_level.png" width="200"/> | 1 | as loaded | 15 min | 1.1 g |
| `connector_end.stl` | <img src="print/png/connector_end.png" width="200"/> | 1 | as loaded | 12 min | 0.7 g |

## Standard Hardware

Cylinder head screws (socket head). All screws cut straight into the plastic, no nuts needed. Tool: 2.5 mm hex key.

The screw holes in the connectors are 2.53 mm wide. Connectors printed before December 2026 have 3.0 mm holes: they still fit, but if a screw does not grip there, print that connector again. The holes the M3×25mm screws pass through in `connector_level` are 3.3 mm wide, so that the screw pulls the parts together. Not test printed yet.

| Where | Screws |
| ----- | ------ |
| `connector_end` | 2 × M3×16mm, one for each of the two holders |
| `connector_bottom_cap` with `connector_top_cap` | 1 × M3×20mm, holds a group of four holders |
| `connector_level`, lower holders | 2 × M3×16mm |
| `connector_level`, upper holders | 2 × M3×25mm, they reach into the `connector_end` on top of the upper holders (which then needs no M3×16mm screws of its own) |

### Example: 2×3 holders with a 1×3 step behind them

| Without paints | From below, with the screws |
| --- | --- |
| <img src="./print/rendering/empty.png" width="400" alt="The example rack without paints"> | <img src="./print/rendering/below.png" width="400" alt="The example rack from below"> |

| Part | Qty |
| ---- | --- |
| Paint holders | 9 |
| `connector_top_cap` and `connector_bottom_cap` | 2 each |
| `connector_end` | 8 |
| `connector_level` | 2 |
| M3×16mm | 16 |
| M3×20mm | 2 |
| M3×25mm | 4 |

## Assembly

All screws are inserted from below.

1. Place the holders of the lower level next to each other.
2. Where four holders meet, put a `connector_top_cap` in from above. Where two holders meet at the outer edge, put in a `connector_end`. For a second level, use a `connector_level` instead on the side where the step goes.
3. Screw the groups of four from below, each with a `connector_bottom_cap` and one M3×20mm screw.
4. Screw the end connectors (M3×16mm) and the lower side of the level connectors (M3×16mm).
5. Set the upper holders onto the level connectors and put `connector_end` pieces in from above.
6. Screw the upper side of the level connectors with M3×25mm and the remaining end connectors with M3×16mm.

See the animation below as an example:
<img src="./print/assembly.gif" alt="Assembly animation">

## Development

Contributions are welcome.
See `CONTRIBUTING.md` for details and follow the `CODE_OF_CONDUCT.md` when contributing.

## License

This project is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0) — see `LICENSE.txt` for details or visit http://creativecommons.org/licenses/by-sa/4.0/

## Authors

- Simon Gerlach <https://github.com/Smengerl>

---

If something in this README is missing or unclear, please open an issue in the repository so the instructions can be improved.
