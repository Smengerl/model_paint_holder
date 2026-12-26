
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


![Example assembly](./print/zsb/full.png)

| Modules and screws | Filled with paints | A larger rack |
| ------------------ | ------------------ | ------------- |
| <img src="./print/example_1.jpg" width="320" alt="Modules and screws before assembly"> | <img src="./print/example_2.jpg" width="320" alt="Small holder filled with paints"> | <img src="./print/example_3.jpg" width="320" alt="A larger three-by-six rack"> |


## 3D Printed Parts 

Refer to the `print/stl/` and `print/png/` folders for all printable parts and preview images.

| Filename | Thumbnail | Notes |
| -------- | --------  | ----- | 
| `./print/stl/revell_color.stl`          | <img src="./print/png/revell_color.png" alt="Revell color holder" width="300"/> | Revell Color |
| `./print/stl/revell_email_color.stl`          | <img src="./print/png/revell_email_color.png" alt="Citadel color holder" width="300"/> | Revell Email Color |
| `./print/stl/citadel_color.stl`          | <img src="./print/png/citadel_color.png" alt="Citadel color holder" width="300"/> | Citadel Color |
| `./print/stl/connector_bottom_cap.stl`          | <img src="./print/png/connector_bottom_cap.png" alt="Bottom part of connector for 4 colors" width="300"/> | Bottom part of connector for 4 paints (fix with M3×25mm screws to 4-paint top cap)|
| `./print/stl/connector_top_cap.stl`          | <img src="./print/png/connector_top_cap.png" alt="Top part of connector for 4 colors" width="300"/> | Top part of connector for 4 paints |
| `./print/stl/connector_level.stl`          | <img src="./print/png/connector_level.png" alt="Connector to mount colors in different levels" width="300"/> | Connector to mount paints in different levels (fix with M3×20mm screws to two paint top cap)|
| `./print/stl/connector_end.stl`          | <img src="./print/png/connector_end.png" alt="Two color top cap" width="300"/> | Two paint top cap (fix with M3×16mm screws) |

### Printing Settings

- Connectors should be printed with the flat top (if present) facing down
- Maximum 20% infill or no infill for paint holders with 2 perimeters to save filament
- 100% infill recommended for connectors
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
| `connector_top_cap.stl` | <img src="print/png/connector_top_cap.png" width="200"/> | 1 | as loaded | 16 min | 1.2 g |
| `connector_bottom_cap.stl` | <img src="print/png/connector_bottom_cap.png" width="200"/> | 1 | as loaded | 16 min | 1.0 g |
| `connector_level.stl` | <img src="print/png/connector_level.png" width="200"/> | 1 | as loaded | 15 min | 1.1 g |
| `connector_end.stl` | <img src="print/png/connector_end.png" width="200"/> | 1 | as loaded | 12 min | 0.6 g |

## Standard Hardware

- M3×16mm cylinder head screws: 2 per end connector (`connector_end`), one for each of the two modules
- M3×20mm cylinder head screws: 4 per level connector (`connector_level`), two screwed upwards into the upper left and upper right holder and two screwed downwards into the lower left and lower right holder
- M3×25mm cylinder head screws: 1 per bottom cap (`connector_bottom_cap`); this one screw holds a group of four modules together with its top cap

## Assembly

- Place as many modules next to each other as needed and connect them using level connectors if desired. 
- Place top caps on adjacent modules at the same level. 
- Screw groups of four from below using the corresponding bottom cap with M3×25mm screws. 
- Screw two adjacent modules at the edge with M3×16mm screws. 
- Screw each level connector with four M3×20mm screws: two upwards into the upper left and upper right holder, two downwards into the lower left and lower right holder. 


See the video below as an example: 
<img src="./print/assembly.gif" alt="Assembly animation">

## Development

Contributions are welcome.
See `CONTRIBUTING.md` for details and follow the `CODE_OF_CONDUCT.md` when contributing.

## License

This project is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0) — see `LICENSE.txt` for details or visit http://creativecommons.org/licenses/by-sa/4.0/

## Authors

- Simon Gerlach <https://github.com/Smenger>

---

If something in this README is missing or unclear, please open an issue in the repository so the instructions can be improved.
