# BeagleBone AI-64 Stands

3D-printable desk stands for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io). Two orientations are included: a [horizontal stand](#horizontal-stand) and a [vertical ports-down stand](#vertical-stand).

---

## Horizontal Stand

Holds the board horizontally, connectors up, with its heatsink hanging into an open frame 30 mm above the desk.

![BeagleBone AI-64 horizontal stand with board](bbai64-stand-with-board.png)

### Files

| File | Description |
|---|---|
| `bbai64-stand.sc` | Parametric SolidCraft design (open and edit in SolidCraft) |
| `bbai64-stand.stl` | Mesh export ready for 3D-printer slicers |
| `bbai64-stand.step` | STEP export for other CAD tools |

### Design

- Base plate: 111 × 89 × 3 mm with an 81 × 60 mm opening under the heatsink; the board sits 4 mm in from the plate edge.
- Four screw posts on the board's 3.2 mm mounting holes (`MH1`, `MH2`, `MH3`, `MH9`), positioned from the official Rev B1 3D model (board lower-left corner at `(0, 0)`, connectors up): `(2.847, 2.749)`, `(2.999, 44.074)`, `(3.966, 76.387)`, `(98.683, 76.387)`.
- Each screw post tapers 10 → 6 mm to z = 20 mm, then rises as a 4.8 mm shank to z = 30 mm (0.31 mm clear of the heatsink base plate at `MH1`) with a centered 3 mm hole 9 mm deep for M3 screws.
- A fifth post (same taper, 4.6 mm shank, no hole) supports the corner without a mounting hole at `(100.0, 1.1)`, with ~80% of its top under the board. A 1.6 × 1.6 mm pocket 0.8 mm deep (`D42 relief`) clears underside diode `D42`, and the neighboring 0201 resistors clear the post by ~0.4 mm.
- Editable parameters in `bbai64-stand.sc`: `plate_t`, `standoff_top`, `shank_h`, `post_base_d`, `post_mid_d`, `screw_top_d`, `post_top_d`, `pilot_d`, `pilot_depth`.

![BeagleBone AI-64 horizontal stand](bbai64-stand.png)

### Print and Assembly

- **Print settings:** PLA or PETG, 0.2 mm layer height, 4 walls, 15% infill, flat base down, no supports.
- **Hardware:** 4 × M3 × 8 mm screws with head diameter ≤ 5.5 mm (`C6`, a 1206 capacitor, sits ~0.45 mm from a 5.5 mm head at `MH9`). The 3 mm holes accept M3 screws with minimal thread cutting (0.9 mm shank wall).

---

## Vertical Stand

Holds the board vertically on **4 posts only** (one per mounting hole, no 5th post), with all bottom ports aiming straight down and **3 inches (76.2 mm)** of clearance above the base.

![BeagleBone AI-64 vertical stand with board](bbai64-vertical-stand-with-board.png)

### Files

| File | Description |
|---|---|
| `bbai64-vertical-stand.sc` | Parametric SolidCraft design (open and edit in SolidCraft) |
| `bbai64-vertical-stand.stl` | Mesh export ready for 3D-printer slicers |
| `bbai64-vertical-stand.step` | STEP export for other CAD tools |

### Design

- Overall envelope: 114 × 72 × 170.05 mm (fits standard 180 mm+ print beds).
- **Port clearance:** The lowest port (Ethernet RJ45, protruding 2.57 mm past the PCB edge) sits **76.23 mm (3.00 in)** above the top of the 6 mm base and **82.23 mm (3.24 in)** above the desk.
- **Open cable routing:** The U-shaped base leaves an 82 mm wide open channel directly under all ports (front-open for easy access) and an 82 × 73.2 mm rounded pass-through window in the back frame so cables can route straight out the back.
- **4 mounting posts:** Tapered 11 → 6 mm over 20 mm, then a 4.8 mm × 10 mm shank (0.31 mm clear of the heatsink base plate at `MH1`) with centered 3 mm × 9 mm holes for M3 screws. Posts position the PCB 30 mm forward of the back frame, leaving 11.7 mm of open airflow behind the vertical heatsink fins.
- **Stiffness & stability:** 6 mm base and back frame with 4 mm outer triangular gussets/spine ribs (outside the board envelope). Combined stand + board center of mass stays inside the 114 × 72 mm footprint with ≥ 27.5 mm tipping margin in every direction.
- Editable parameters in `bbai64-vertical-stand.sc`: `base_t`, `port_clearance`, `port_overhang`, `pcb_bottom_z`, `back_offset`, `back_t`, `foot_front`, `rib_t`, `shank_h`, `post_base_d`, `post_mid_d`, `screw_top_d`, `pilot_d`, `pilot_depth`.

![BeagleBone AI-64 vertical stand](bbai64-vertical-stand.png)

### Print and Assembly

- **Print orientation:** **Lay flat on the back face** (with the 4 posts pointing straight up — rotate −90° about X / "Place on Face" in your slicer). In this orientation the stand has **zero overhangs**, requires **no supports**, prints continuous layers along the full height of the frame, and prints the M3 holes vertically.
- **Print settings:** PLA or PETG, 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware:** 4 × M3 × 8 mm screws with head diameter ≤ 5.5 mm (same as the horizontal stand).

---

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
