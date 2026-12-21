# BeagleBone AI-64 Enclosed Case

A 3D-printable enclosed case for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
Stands on **4 short corner legs (`6.5 mm`)** for unrestricted bottom intake airflow, with **240 hexagonal vents** across the floor, roof, and all four walls, top slots above the **P8 and P9 headers**, and a smooth rounded left-side finger cutout for the microSD slot and buttons — all designed to print **100% support-free**.

![BeagleBone AI-64 enclosed case](bbai64-case-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-case-bottom.sc` | Parametric SolidCraft bottom tray (sits flat on `Z = 0`) |
| `bbai64-case-top.sc` | Parametric SolidCraft top lid (oriented flat-roof-down on `Z = 0`, print-ready) |
| `bbai64-case-foot.sc` | Parametric SolidCraft short corner leg (6.5 mm tall, oriented top-down on `Z = 0`, print-ready) |
| `bbai64-case-assembly.sc` | SolidCraft assembly with linked bottom, top, 4 × corner legs, Rev B1 board, 8 × ISO 4762 M3 × 8 mm screws (board + legs), and 4 × ISO 10642 M3 × 30 mm countersunk lid screws |
| `bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl` | Slicer-ready meshes (all already oriented flat on `Z = 0`, zero supports; single `bbai64-case-foot.stl` also included) |
| `bbai64-case-bottom.step`, `bbai64-case-top.step`, `bbai64-case-foot.step` | STEP exports for other CAD tools |

## Design

- **Outer envelope:** 123.5 × 96.0 × 56.5 mm assembled (`50.0 mm` case body + `6.5 mm` corner legs; 3 mm walls, R6 rounded corners), split at `Z = 26.0 mm` above the case floor (26 mm bottom tray + 24 mm top lid).
- **Short corner legs (`6.5 mm`):** Four tapered cylindrical legs (`Ø12 → Ø10.5 mm`, flush with the R6 outer corners) lift the 96-hex bottom grille `6.5 mm` off the desk so cool air flows freely underneath and up through the heatsink. Each leg bolts to the bottom of a corner pillar with an `M3 × 8 mm` socket head cap screw recessed `0.5 mm` above the desk.
- **240 hexagonal airflow vents:**
  - **Bottom & top honeycomb:** 96 floor hexes directly beneath the heatsink (`3.7 mm` plenum air gap under the fins) and 68 roof hexes cleanly framed around the P8/P9 header slots (`7.2 mm` openings, `2.0 mm` solid webs).
  - **All four walls:** 76 vertical-wall elongated hexagons (`43.2°` peak slope — zero overhangs > 45°), with matching continuous 8-hex rows on both left and right walls and 11-hex front/lower-rear rows aligned straight through the front-to-back heatsink fins.
- **Top P8 & P9 header slots:** Rounded slots directly above the `P9` (`61.5 × 8.1 mm`, R2) and `P8` (`66.6 × 8.1 mm`, R2) cape headers with `1.5 mm` clearance all around for jumper wires or ribbon connectors.
- **Rounded finger hole (left wall):** A smooth `20 × 12 mm` (R5) rounded cutout centered on the split line for easy finger access to the `microSD` card slot and `Power`/`Reset`/`Boot` tactile buttons, framed cleanly between two continuous 8-hexagon rows.
- **Rear port cutouts:** Open-edge notches along the split line (zero bridging) for Gigabit Ethernet (`RJ45`), Dual `USB-A`, `Mini DisplayPort`, `5V DC` barrel jack, and `USB-C`.
- **Internal board mounting:** 4 × M3 screw posts (`4.8 mm` shanks clearing the heatsink by `0.31 mm` at `MH1`, centered `3 mm × 9 mm` holes) plus the 5th corner support post at `(100.0, 1.1)` with the `D42 relief` pocket.

![BeagleBone AI-64 case rear ports and finger cutout](bbai64-case-ports.png)

![BeagleBone AI-64 mounted in bottom tray](bbai64-case-open.png)

## Print and Assembly

- **Print orientation:** All STLs (`bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl`) are **already oriented print-side down on `Z = 0`** (bottom tray upright, top lid upside down, legs top-down). Every part has **zero overhangs > 45°** and prints with **no supports**.
- **Print settings:** PLA or PETG (PETG recommended for sustained warm loads), 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware:**
  - 8 × **M3 × 8 mm** socket head cap screws (ISO 4762, head diameter ≤ 5.5 mm): 4 to mount the board inside the bottom tray + 4 to fasten the corner legs from underneath (recessed 0.5 mm off the desk).
  - 4 × **M3 × 30 mm** countersunk flat-head socket screws (ISO 10642) to fasten the top lid flush into the 4 corner pillars.

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
