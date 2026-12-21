# BeagleBone AI-64 Vertical Stand

A 3D-printable vertical desk stand for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
Holds the board vertically on **4 posts only** (one per mounting hole, no 5th post), with all bottom ports aiming straight down and **3 inches (76.2 mm)** of clearance above the base.

![BeagleBone AI-64 vertical stand with board](bbai64-vertical-stand-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-vertical-stand.sc` | Parametric SolidCraft design (open and edit in SolidCraft) |
| `bbai64-vertical-stand-assembly.sc` | SolidCraft assembly with the linked stand, Rev B1 board, and 4 × ISO 4762 M3 × 8 mm socket head cap screws |
| `bbai64-vertical-stand.stl` | Mesh export ready for 3D-printer slicers |
| `bbai64-vertical-stand.step` | STEP export for other CAD tools |

## Design

- **Envelope & wide stance:** 146 × 102 × 171.55 mm (fits standard 180 mm+ print beds). The flared 7 mm thick base (`146 × 102 mm`) keeps the combined stand + board center of mass low (`Z ≈ 95 mm`) with wide tipping margins in every direction: **37.8 mm (21.7°)** rear, **64.2 mm (34.1°)** front, and **≥ 69.9 mm (≥ 36.4°)** sideways.
- **Port clearance:** The lowest port (Ethernet RJ45, protruding 2.57 mm past the PCB edge) sits **76.23 mm (3.00 in)** above the top of the 7 mm base and **83.23 mm (3.28 in)** above the desk.
- **Open cable routing:** The U-shaped base leaves an 81 mm wide open channel directly under all ports (front-open for easy access) and an 81 × 73.2 mm rounded pass-through window in the back frame so cables can route straight out the back.
- **4 mounting posts:** Tapered 11 → 6 mm over 32 mm, then a 4.8 mm × 10 mm shank (0.31 mm clear of the heatsink base plate at `MH1`) with centered 3 mm × 9 mm holes for M3 screws. Posts place the PCB 42 mm forward of the back frame, leaving 23.7 mm of open airflow behind the vertical heatsink fins.
- **Trussed structure:** 6 mm back frame with an upper diagonal brace triangulating the tall right upright (`MH1`), lateral base stabilizer wings, and 5 mm open-truss side gussets (40° self-supporting struts) for high rigidity with low upper mass.
- Editable parameters in `bbai64-vertical-stand.sc`: `base_t`, `port_clearance`, `port_overhang`, `pcb_bottom_z`, `back_offset`, `back_t`, `foot_front`, `foot_flare`, `rib_t`, `shank_h`, `post_base_d`, `post_mid_d`, `screw_top_d`, `pilot_d`, `pilot_depth`.

![BeagleBone AI-64 vertical stand](bbai64-vertical-stand.png)

## Print and Assembly

- **Print orientation:** **Lay flat on the back face** (with the 4 posts pointing straight up — rotate −90° about X / "Place on Face" in your slicer). In this orientation the stand has **zero overhangs** (full 146 mm flat rear base edge, 40° trussed gussets), requires **no supports**, prints continuous layers along the full height of the frame, and prints the M3 holes vertically.
- **Print settings:** PLA or PETG, 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware:** 4 × M3 × 8 mm socket head cap screws (head diameter ≤ 5.5 mm).

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
