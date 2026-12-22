# PocketBeagle 2 Enclosed Case

A pocket-sized, screw-free, snap-together 3D-printable case for the PocketBeagle 2, modeled in [SolidCraft](https://solidcraft.io).
The PocketBeagle 2 has no mounting holes, so the board is **held between the tray and the lid**: it drops onto supports in the tray, and pads in the snap-on lid keep it there. The board sits headers-up, with open slots over **P1 and P2**, access to USB-C, microSD and the UART connector, press-through **USER** and **PWR** buttons in the floor, and four snap-in legs.

![PocketBeagle 2 enclosed case](pb2-case-with-board.png)

## Files

| File | Description |
|---|---|
| `pb2-case-bottom.sc` | Parametric SolidCraft bottom tray (sits flat on `Z = 0`) |
| `pb2-case-top.sc` | Parametric SolidCraft snap-on top lid (oriented flat-roof-down on `Z = 0`, print-ready) |
| `pb2-case-foot.sc` | Parametric SolidCraft snap-in leg (`5 mm` tall, oriented on its side on `Z = 0` for snap-arm strength) |
| `pb2-case-assembly.sc` | SolidCraft assembly with linked bottom, lid and 4 × legs, plus a simplified PocketBeagle 2 board model with a microSD card |
| `pb2-case-bottom.stl`, `pb2-case-top.stl`, `pb2-case-feet-x4.stl` | Slicer-ready meshes (all already oriented flat on `Z = 0`, zero supports; single `pb2-case-foot.stl` also included) |
| `pb2-case-bottom.step`, `pb2-case-top.step`, `pb2-case-foot.step` | STEP exports for other CAD tools |

## Design

- **Envelope:** `62.2 × 42.2 × 19.2 mm` assembled (`14.2 mm` case body + `5 mm` legs), `3 mm` walls, `2 mm` floor and roof. The inner walls follow the rounded `55 × 35 mm` PCB with `0.6 mm` clearance all around.
- **Board retention without screws:** four corner supports and two mid supports carry the PCB `7.3 mm` above the case bottom; four lid pads stop `0.15 mm` above a nominal `1.6 mm` PCB.
- **Snap-on lid:** four internal snap tongues (`7 mm` wide, `1 mm` thick, `0.35 mm` engagement) click into grooves inside the front and rear tray walls.
- **Header slots:** `47.6 × 6.4 mm` openings over P1 and P2, engraved `P1` / `P2`. The headers sit just below the roof, so capes and jumper wires plug in from above.
- **Ports:** `13.2 × 7.2 mm` USB-C opening for molded plugs, a finger notch above the microSD card (it slides out over the USB-C connector), and a notch for the 3-pin UART plug at the opposite end.
- **Floor buttons:** `USER` and `PWR` are flexing `1.2 mm` tongues with nubs `0.3 mm` below the board's buttons. Press them from underneath. The slot beside `PWR` shows the user LEDs, and a small window near the leg shows the power and charge LEDs.
- **Vents:** 22 floor hexes under the processor side, 17 roof hexes, and 13 wall hexes. The legs keep the floor vents and buttons clear of the desk.

![USB-C and microSD end](pb2-case-ports.png)

![PocketBeagle 2 inside the bottom tray](pb2-case-open.png)

![Underside with floor vents, buttons and legs](pb2-case-underside.png)

### Changing parameters

Each part is its own design, so shared sizes must be changed in every part that uses them:

- `wall_t`: set the same value in the bottom and the lid.
- `floor_t` (bottom): the leg barbs are sized for a `2 mm` floor.
- `pcb_z` (bottom): the split plane, snap grooves, USB-C opening and button nubs follow it.
- `lid_h` (lid): the snap tongues follow it. The roof opening clears the headers at the default `5.3 mm`.

## Print and Assembly

- **Print orientation:** all STLs are **already oriented print-side down on `Z = 0`** (tray upright, lid upside down, legs on their side). They print with **no supports**; the only steep overhangs are the `0.4 mm`-deep engraved labels on the bed side.
- **Print settings:** PETG recommended for the snaps and button tongues (PLA is stiffer and more brittle), 0.2 mm layer height, 4 walls, 15% infill, no supports. About 14 g and 1.5 hours in total with a generic 0.4 mm nozzle profile.
- **Hardware:** none.
- **Assembly:**
  1. Push the four legs into the floor sockets until they click.
  2. Lower the board into the tray, headers up, with USB-C at the large opening.
  3. Press the lid down evenly until all four tongues click.

## Sources

Board geometry referenced from the [PocketBeagle 2 hardware repository](https://openbeagle.org/pocketbeagle/pocketbeagle-2) (3D model, and the rev A board layout for part placement).
