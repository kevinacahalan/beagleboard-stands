# BeagleBone AI-64 Enclosed Case

A compact, snug-fit 3D-printable enclosed case for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
Hugs the PCB within `1.0 mm` on all sides, stands on **4 short corner legs (`6.5 mm`)** for bottom airflow, wraps **272 hexagonal vents** around the floor, roof, and all four walls, features a recessed rear I/O bezel, top slots over the **P8 and P9 headers**, and a generous rounded left-side finger hole — all designed to print **100% support-free**.

![BeagleBone AI-64 enclosed case](bbai64-case-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-case-bottom.sc` | Parametric SolidCraft bottom tray (sits flat on `Z = 0`) |
| `bbai64-case-top.sc` | Parametric SolidCraft top lid (oriented flat-roof-down on `Z = 0`, print-ready) |
| `bbai64-case-foot.sc` | Parametric SolidCraft short corner leg (`6.5 mm` tall, oriented top-down on `Z = 0`, print-ready) |
| `bbai64-case-assembly.sc` | SolidCraft assembly with linked bottom, top, 4 × corner legs, Rev B1 board, 4 × ISO 10642 M3 × 30 mm countersunk screws (clamping lid + board + bottom), and 4 × ISO 4762 M3 × 8 mm leg screws |
| `bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl` | Slicer-ready meshes (all already oriented flat on `Z = 0`, zero supports; single `bbai64-case-foot.stl` also included) |
| `bbai64-case-bottom.step`, `bbai64-case-top.step`, `bbai64-case-foot.step` | STEP exports for other CAD tools |

## Design

- **Compact, snug envelope:** `110.5 × 88.2 × 55.5 mm` assembled (`49.0 mm` case body + `6.5 mm` corner legs; `3 mm` walls, R5 rounded corners). Inner walls hug the `102.5 × 80.0 mm` PCB with `1.0 mm` clearance on left, right, and rear (`1.2 mm` front), split at `Z = 26.0 mm` above the case floor.
- **Single-stack 4-screw assembly:** Four tapered internal lid pillars descend directly onto `MH1`, `MH2`, `MH3`, and `MH9` (`Ø5.2 mm` shanks clearing `C6` and SMT nuts), so **4 × M3 × 30 mm** countersunk screws clamp the top lid, board, and bottom tray together cleanly with zero wasted outer corner space. The 5th corner support post at `(100.0, 1.1)` with `D42 relief` supports the unmounted PCB corner.
- **Short corner legs (`6.5 mm`):** Four tapered legs (`Ø10.0 → Ø8.8 mm`) bolt directly beneath the 4 corner post bases (`MH1`, `MH3`, `MH9`, and 5th post) using **4 × M3 × 8 mm** socket head cap screws recessed `0.5 mm` above the desk, lifting the 80-hex floor grille off the desk for bottom-to-top convection.
- **272 hexagonal airflow vents:**
  - **Floor & roof honeycomb:** 80 floor hexes directly under the heatsink (`3.7 mm` plenum air gap under the fins) and 49 roof hexes framed cleanly around the P8/P9 slots (`7.0 mm` openings, `2.0 mm` webs).
  - **Four-wall staggered honeycomb:** 143 vertical-wall elongated hexagons (`42.9°` peak slope — zero overhangs > 45°) in two staggered rows per half (25 front, 25 lower-rear directly behind the heatsink fins, 19 right, and 15 left per half), flowing seamlessly above, below, and around the finger cutout.
- **Recessed rear I/O panel:** All five rear ports (`RJ45`, Dual `USB-A`, `Mini DisplayPort`, `5V DC` barrel jack, and oval `USB-C`) sit nearly flush inside a `0.8 mm` 45°-beveled recessed I/O bezel with individual rounded-corner cutouts and clean mullions (all open along the split seam — zero bridging).
- **Generous rounded finger hole (left wall):** A `28 × 16 mm` (R7) smooth rounded opening centered on the split line for easy finger access to the `microSD` card slot and all three tactile buttons (`Power`, `Reset`, `Boot`).
- **Top P8 & P9 header slots:** Rounded slots directly above `P9` (`61.5 × 8.1 mm`, R2) and `P8` (`66.6 × 8.1 mm`, R2) with `1.5 mm` clearance all around for jumper wires or ribbon headers.

![BeagleBone AI-64 case rear I/O bezel and finger cutout](bbai64-case-ports.png)

![BeagleBone AI-64 snug fit inside bottom tray](bbai64-case-open.png)

## Print and Assembly

- **Print orientation:** All STLs (`bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl`) are **already oriented print-side down on `Z = 0`** (bottom tray upright, top lid upside down, legs top-down). Every part has **zero overhangs > 45°** and prints with **no supports**.
- **Print settings:** PLA or PETG (PETG recommended for sustained warm loads), 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware (8 screws total):**
  - 4 × **M3 × 30 mm** countersunk flat-head socket screws (ISO 10642) — clamp top lid, board, and bottom tray together through `MH1`, `MH2`, `MH3`, `MH9`.
  - 4 × **M3 × 8 mm** socket head cap screws (ISO 4762) — attach the 4 corner legs from underneath (recessed `0.5 mm` off the desk).

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
