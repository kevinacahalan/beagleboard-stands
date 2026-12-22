# BeagleBone AI-64 Enclosed Case

A compact, snug-fit, snap-together 3D-printable case for the BeagleBone AI-64, modeled in [SolidCraft](https://solidcraft.io).
Hugs the PCB within `1.0 mm` on all sides, **snaps together cleanly with zero exterior screws** (snap-on lid + 4 symmetric snap-in corner legs), wraps **256 hexagonal vents** around the floor, roof, and all four walls, and features a rounded, `43°`-chamfered recessed rear I/O bay with generous standard-cable clearances, top slots above the **P8 and P9 headers**, and a generous rounded left-side finger cutout — all designed to print **100% support-free**.

![BeagleBone AI-64 enclosed case](bbai64-case-with-board.png)

## Files

| File | Description |
|---|---|
| `bbai64-case-bottom.sc` | Parametric SolidCraft bottom tray (sits flat on `Z = 0`) |
| `bbai64-case-top.sc` | Parametric SolidCraft snap-on top lid (oriented flat-roof-down on `Z = 0`, print-ready) |
| `bbai64-case-foot.sc` | Parametric SolidCraft snap-in short leg (`6.5 mm` tall, oriented flat on its side on `Z = 0` for lengthwise snap-arm strength) |
| `bbai64-case-assembly.sc` | SolidCraft assembly with linked bottom, snap-on top lid, 4 × symmetric snap-in legs, Rev B1 board, and 4 × ISO 4762 M3 × 8 mm board screws |
| `bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl` | Slicer-ready meshes (all already oriented flat on `Z = 0`, zero supports; single `bbai64-case-foot.stl` also included) |
| `bbai64-case-bottom.step`, `bbai64-case-top.step`, `bbai64-case-foot.step` | STEP exports for other CAD tools |

## Design

- **Compact, snug envelope:** `110.5 × 88.2 × 55.5 mm` assembled (`49.0 mm` case body + `6.5 mm` snap-in legs; `3 mm` walls, R5 rounded corners). Inner walls hug the `102.5 × 80.0 mm` PCB with `1.0 mm` clearance on left, right, and rear (`1.2 mm` front), split at `Z = 26.0 mm` above the case floor.
- **Screw-free snap-on top lid:** Four hidden internal cantilever snap tongues (`12 mm` wide, `9.5 mm` flex length for ~1.0% peak strain in PLA/PETG, `40.6°` snap beads) engage hidden V-groove catches inside the bottom tray walls (2 front, 1 left, 1 right), keeping the roof and exterior walls 100% smooth and screw-free.
- **4 symmetric snap-in legs (`6.5 mm` tall):** Placed symmetrically at all four corners (`15.5 mm` inset from left/right, `13.7 mm` from front/rear), each `11 × 8 mm` tapered foot clicks straight into a `6.0 × 8.3 mm` floor socket via dual cantilever snap arms with `42°` retention barbs — **zero screws**, lifting the 70-hex bottom grille `6.5 mm` off the desk for bottom-to-top convection. Feet print flat on their side so continuous filament extrusions run the full length of the snap arms.
- **256 hexagonal airflow vents:**
  - **Floor & roof honeycomb:** 70 floor hexes directly beneath the heatsink (`3.7 mm` plenum air gap under the fins) and 51 roof hexes across the screw-free lid (`7.0 mm` openings, `2.0 mm` webs).
  - **Four-wall staggered honeycomb:** 135 vertical-wall elongated hexagons (`42.9°` peak slope — zero overhangs > 45°) in two staggered rows per half, flowing cleanly around the finger cutout and internal snap zones, with 25 lower-rear hexes aligned directly behind the front-to-back heatsink fins.
- **Rounded & chamfered recessed rear I/O bay (cable-verified):** A single `1.5 mm`-deep recessed I/O bay (`R3.5` rounded corners with a continuous `43°` chamfered perimeter bevel — zero printing overhangs) brings the recessed inner wall (`Y = 82.5 mm`) flush with the `RJ45`, Dual `USB-A`, and `5V DC` faces, with tailored rounded port cutouts centered on each connector's true receptacle axis so standard molded cable plug boots — including chunky `13.5 × 9.5 mm` `Mini DisplayPort` and `13.0 × 7.5 mm` `USB-C` boots — seat all the way to each receptacle with zero interference.
- **Generous rounded finger hole (left wall):** A `28 × 16 mm` (R7) smooth rounded opening centered on the split line for easy finger access to the `microSD` card slot and all three tactile buttons (`Power`, `Reset`, `Boot`).
- **Top P8 & P9 header slots:** Rounded slots directly above `P9` (`61.5 × 8.1 mm`, R2) and `P8` (`66.6 × 8.1 mm`, R2) with `1.5 mm` clearance all around for jumper wires or ribbon headers.
- **Internal board mounting:** 4 × M3 screw posts (`4.8 mm` shanks clearing the heatsink by `0.31 mm` at `MH1`, centered `3 mm × 9 mm` holes) plus the 5th corner support post at `(100.0, 1.1)` with `D42 relief`.

![BeagleBone AI-64 case rear I/O bezel and finger cutout](bbai64-case-ports.png)

![BeagleBone AI-64 mounted inside bottom tray](bbai64-case-open.png)

## Print and Assembly

- **Print orientation:** All STLs (`bbai64-case-bottom.stl`, `bbai64-case-top.stl`, `bbai64-case-feet-x4.stl`) are **already oriented print-side down on `Z = 0`** (bottom tray upright, top lid upside down, snap-in legs flat on their side for continuous-grain snap arms). Every part has **zero overhangs > 45°** and prints with **no supports**.
- **Print settings:** PLA or PETG (PETG recommended for warm loads and even springier snap clips), 0.2 mm layer height, 4 walls, 15% infill, no supports.
- **Hardware (only 4 screws total!):**
  - 4 × **M3 × 8 mm** socket head cap screws (ISO 4762, head diameter ≤ 5.5 mm) to bolt the BeagleBone AI-64 into the bottom tray.
  - Lid and all 4 corner legs snap on with **no additional fasteners**.

## Sources

Board geometry referenced from the [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64) (Rev B1 3D model, placement list, and dimension drawing).
