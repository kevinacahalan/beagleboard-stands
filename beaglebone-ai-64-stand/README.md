# BeagleBone AI-64 Stand (Horizontal)

A 3D-printable horizontal desk stand for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
The board sits connectors up with its heatsink hanging into an open frame, 30 mm above the desk.

![BeagleBone AI-64 stand with board](bbai64-stand-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-stand.sc` | Parametric SolidCraft design (open and edit in SolidCraft) |
| `bbai64-stand-assembly.sc` | SolidCraft assembly with the linked stand, Rev B1 board, and 4 × ISO 4762 M3 × 8 mm socket head cap screws |
| `bbai64-stand.stl` | Mesh export ready for 3D-printer slicers |
| `bbai64-stand.step` | STEP export for other CAD tools |

## Design

- Base plate: 111 × 89 × 3 mm with an 81 × 60 mm opening under the heatsink; the board sits 4 mm in from the plate edge.
- Four screw posts on the board's 3.2 mm mounting holes (`MH1`, `MH2`, `MH3`, `MH9`), positioned from the official Rev B1 3D model (board lower-left corner at `(0, 0)`, connectors up): `(2.847, 2.749)`, `(2.999, 44.074)`, `(3.966, 76.387)`, `(98.683, 76.387)`.
- Each screw post tapers 10 → 6 mm to z = 20 mm, then rises as a 4.8 mm shank to z = 30 mm (0.31 mm clear of the heatsink base plate at `MH1`) with a centered 3 mm hole 9 mm deep for M3 screws.
- A fifth post (same taper, 4.6 mm shank, no hole) supports the corner without a mounting hole at `(100.0, 1.1)`, with ~80% of its top under the board. A 1.6 × 1.6 mm pocket 0.8 mm deep (`D42 relief`) clears underside diode `D42`, and the neighboring 0201 resistors clear the post by ~0.4 mm.
- Editable parameters in `bbai64-stand.sc`: `plate_t`, `standoff_top`, `shank_h`, `post_base_d`, `post_mid_d`, `screw_top_d`, `post_top_d`, `pilot_d`, `pilot_depth`.

![BeagleBone AI-64 stand](bbai64-stand.png)

## Print and Assembly

- **Print settings:** PLA or PETG, 0.2 mm layer height, 4 walls, 15% infill, flat base down, no supports.
- **Hardware:** 4 × M3 × 8 mm socket head cap screws (head diameter ≤ 5.5 mm; `C6`, a 1206 capacitor, sits ~0.45 mm from a 5.5 mm head at `MH9`). The 3 mm holes accept M3 screws with minimal thread cutting (0.9 mm shank wall).

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
