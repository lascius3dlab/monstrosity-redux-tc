# Monstrosity Redux TC

A 2-tool, full-tool toolchanger built around the [**Monstrosity Redux**](https://github.com/lascius3dlab/monstrosity-redux) toolhead for the Trianglelab CHC XL hotend. Each tool carries its own extruder. It is being designed for an AWD Duender (Ender 3 Max based).

> **Status: work in progress (v4 CAD).** Parts and dimensions may change.

![CAD view of the toolchanger: one tool on the X gantry and one in the right dock](images/toolchanger_cad.png)

*One tool on the gantry, one in the right dock. The printer frame and orange front motor mounts are shown for context and are not included.*

## Features

- Steel-ball kinematic coupling, held by magnets
- Shuttle for an MGN9H carriage on the front face of the X beam
- Docks on a front 2020 bar, each with a retaining magnet and a D2F microswitch to detect a docked tool
- Nozzle wiper and parking stations that use Snapmaker U1 silicone pads
- Cartographer probe on a separate, swappable bolt-on mount

## Printed parts

![Printed parts](images/parts_overview.png)

| Group | Part | Qty |
|---|---|---|
| Toolhead | `Tool_Plate` | 2 |
| Toolhead | `Orbiter_Top_Mount` | 2 |
| Toolhead | `TH_Core` | 2 |
| Toolhead | `TH_Cowl_Body` | 2 |
| Toolhead | `TH_Duct_Left` | 2 |
| Toolhead | `TH_Duct_Right` | 2 |
| Shuttle | `Shuttle_MGN9H` | 1 |
| Shuttle | `Cartographer_Mount` | 1 |
| Docks | `Dock_Left` | 1 |
| Docks | `Dock_Right` | 1 |
| Nozzle wiper | `Wiper_Hanger` | 3 |
| Nozzle wiper | `Brush_Tray` | 1 |
| Nozzle wiper | `Park_Pad_Tray` | 2 |

STL orientation is only a starting point. Check it in your slicer, especially for the cowl, Orbiter mount and Cartographer mount.

## Not included

The printer's front motor mounts are not part of this repo. For the Duender printer files, see [Irbis3D/Duender](https://github.com/Irbis3D/Duender). The docks and wiper hang from a 440 mm 2020 bar across the front, so your front mounts need to hold one.

## Hardware

Quantities are counted from the CAD for two tools. Fasteners, heat-set inserts, belts and wiring are not all modeled, so this list is incomplete.

| Item | Qty |
|---|---|
| Trianglelab CHC XL hotend | 2 |
| Orbiter 2.5 extruder | 2 |
| Orbitool O2S toolhead board | 2 |
| 6 mm steel ball | 3 |
| 10 x 3 mm magnet | 6 |
| 8 x 3 mm magnet | 2 |
| 2 x 10 mm dowel pin | 12 |
| 4 x 16 mm dowel pin | 4 |
| M3x5 stop screw | 2 |
| D2F microswitch | 2 |
| MGN9H rail and carriage | 1 |
| 2020 extrusion, 440 mm (front bar) | 1 |
| Snapmaker U1 brush pad | 1 |
| Snapmaker U1 park pad | 2 |
| Cartographer V4 probe | 1 |

## Files

- `STL/`: printable parts, grouped by assembly
- `STEP/`: one STEP per part
- `STEP/Monstrosity_Redux_TC_Assembly.step`: full toolchanger without the printer frame or motor mounts. The Orbiter and O2S models are left out to keep the file small.

## Known issues

- `Cartographer_Mount` has a sealed internal cavity and is due to be reworked for stiffness.
- The STEP for `Shuttle_MGN9H` has small surface errors. Its STL is repaired.

## Support

If you're feeling generous: [buymeacoffee.com/lascius3d](https://buymeacoffee.com/lascius3d)

## License

Monstrosity Redux TC by lascius3dlab is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may print, share and remix it with credit, under the same license. **Commercial use, including selling the files or printed parts, is not allowed.** See `LICENSE`.

Models of purchased hardware in the assembly STEP are for reference only and belong to their respective owners.
