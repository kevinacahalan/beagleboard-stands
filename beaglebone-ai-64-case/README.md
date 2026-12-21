# BeagleBone AI-64 Enclosed Case

A 3D-printable two-piece enclosed case for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
Designed for high passive airflow across the heatsink and board via **260 hexagonal vents** (floor, roof, and all four walls) while printing **100% support-free**.

![BeagleBone AI-64 enclosed case](bbai64-case-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-case-bottom.sc` | Parametric SolidCraft bottom tray (sits flat on `Z = 0`) |
| `bbai64-case-top.sc` | Parametric SolidCraft top lid (oriented flat-roof-down on `Z = 0`, print-ready) |
| `bbai64-case-assembly.sc` | SolidCraft assembly with linked bottom & top, Rev B1 board, 4 × ISO 4762 M3 × 8 mm board screws, and 4 × ISO 10642 M3 × 30 mm countersunk lid screws |
| `bbai64-case-bottom.stl`, `bbai64-case-top.stl` | Slicer-ready meshes (both already oriented flat on the build plate, zero supports) |
| `bbai64-case-bottom.step`, `bbai64-case-top.step` | STEP exports for other CAD tools |

## Design

- **Outer envelope:** 123.5 × 96.0 × 50.0 mm (3 mm walls, R6 rounded corners), split at `Z = 26.0 mm` (26 mm bottom tray + 24 mm top lid).
- **Hexagonal airflow:**
  - **Bottom & top honeycomb:** 96 floor hexes directly beneath the heatsink (`3.7 mm` plenum air gap under the heatsink fins) and 107 roof hexes across the lid (`7.2 mm` flat-to-flat openings, `2.0 mm` solid webs) for vertical convection.
  - **Four-wall crossflow:** 57 vertical-wall elongated hexagons (`43.3°` peak angle from vertical — zero overhangs > 45°) on the front, rear lower heatsink level, left, and right walls so air flows straight through the front-to-back heatsink fins as well as vertically.
- **Port & access cutouts:** Open-edge notches along the `Z = 26.0 mm` split line (zero bridging when printing either half) for Gigabit Ethernet (`RJ45`), Dual `USB-A`, `Mini DisplayPort`, `5V DC` barrel jack, `USB-C`, and a left-wall access window for the `microSD` card slot and `Power`/`Reset`/`Boot` tactile buttons.
- **Internal board mounting:** Same proven 4 × M3 screw posts (`4.8 mm` shanks clearing the heatsink by `0.31 mm` at `MH1`, centered `3 mm × 9 mm` holes) plus the 5th corner support post at `(100.0, 1.1)` with the `D42 relief` pocket.
- **Flush lid fastening:** 4 outer corner pillars concentric with the R6 corners, using flush 44.2° self-supporting countersinks for `M3 × 30 mm` flat-head socket screws.

![BeagleBone AI-64 case rear ports](bbai64-case-ports.png)

![BeagleBone AI-64 mounted in bottom tray](bbai64-case-open.png)

## Print and Assembly

- **Print orientation:** Both `bbai64-case-bottom.stl` and `bbai64-case-top.stl` are **already oriented print-side down on `Z = 0`** (bottom tray upright, top lid upside down). Both halves have **zero overhangs > 45°** and print with **no supports**.
- **Print settings:** PLA or PETG (PETG recommended for sustained warm loads), 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware:**
  - 4 × **M3 × 8 mm** socket head cap screws (head diameter ≤ 5.5 mm) to mount the board inside the bottom tray.
  - 4 × **M3 × 30 mm** countersunk flat-head socket screws (ISO 10642) to fasten the top lid to the bottom tray.
  - Optional: 4 × peel-and-stick rubber bumper feet (2–4 mm tall) under the four bottom corners to lift the floor hex grille off the desk for maximum bottom-to-top airflow.

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
