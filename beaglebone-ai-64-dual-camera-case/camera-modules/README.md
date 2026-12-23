# Swappable Camera Modules

Snap-on camera modules for the [dual-camera case](../README.md). One printed frame clips into the same four slots as the original IMX219 hood, and a camera plate for each pairing hooks and screws onto it. To change cameras, print another plate; the case does not change.

![Camera modules](camera-modules.png)

## Camera Plates

| Plate | `CSI0` (left in the render) | `CSI1` | Also fits |
|---|---|---|---|
| `plate-imx219-imx477` | IMX219 | [Arducam B0242 IMX477](https://www.arducam.com/b0242-arducam-imx477-hq-camera.html) | |
| `plate-imx477-steval` | Arducam B0242 IMX477 | STEVAL-66GYMAI1 | |
| `plate-steval-x2` | STEVAL-66GYMAI1 | STEVAL-66GYMAI1 | |
| `plate-25x24-steval` | IMX219 | STEVAL-66GYMAI1 | |
| `plate-25x24-x2` | Camera Module 3 | Camera Module 3 | Camera Module 2, Camera Module 3 Wide |
| `plate-38x38-x2` | Raspberry Pi HQ Camera (CS) | Raspberry Pi HQ Camera (CS) | Arducam B0242 |

- Every 25 × 24 mm position takes any board with the Camera Module 2 hole pattern and a lens block up to 11.5 mm square.
- Every 38 × 38 mm position uses the 30 mm hole pattern. Remove the HQ Camera's tripod mount first. The Global Shutter Camera does not fit, because its back cover is too large.
- The STEVAL-56G3MAI1 appears to share the STEVAL-66GYMAI1 board outline, but was not checked separately.

## Files

| File | Description |
|---|---|
| `camera-frame.sc` / `.stl` / `.step` | Snap-on frame, shared by every plate |
| `plates/plate-*.sc` / `.stl` / `.step` | Camera plates |
| `module-*.sc` | Frame, plate, cameras, screws and routed CSI cables for each pairing |
| `camera-modules-assembly.sc` | Full case with the IMX219 + IMX477 module; relink `Camera Module` to view another |
| `models/*.sc` | Simplified camera reference models (not printed) |

## Print and Assembly

- **Print orientation:** STLs are already print-side down. No supports.
- **Print settings:** PETG, 0.2 mm layers, 4 walls, 15% infill. The frame takes about 1 h 20 min and 22 g; each plate takes about 40 to 50 min and 8 to 11 g.
- **Hardware:**

| For | Screws |
|---|---|
| Plate to frame | 2 × M3 × 8 mm |
| Each 25 × 24 mm camera | 4 × M2 × 5 mm |
| Each 38 × 38 mm camera | 4 × M2.5 × 6 mm |
| Each STEVAL board | 2 × M2 × 5 mm, plus two printed clips |

1. Unscrew any CS lens. Mount each camera on the plate **upside down**, with its cable connector toward the plate's screw holes. Press the STEVAL board's connector edge under its clips, then add the two screws.
2. Pass the cables from the case through the frame and plug them into the cameras.
3. Hook the bottom of the plate into the frame, swing it closed, and add the two M3 screws.
4. Snap the frame onto the case, then refit the CS lens.

Rotate the images 180° in software.

## Cables

![CSI cable routing](camera-module-cables.png)

| Camera | Cable from the board's 22-pin connector |
|---|---|
| IMX219, Camera Module 3, HQ Camera | 80 mm, 22-pin to 15-pin, contacts on the same side |
| Arducam B0242 | 80 mm, 22-pin to 22-pin, contacts on the same side |
| STEVAL-66GYMAI1 | 100 mm, 22-pin to 22-pin, contacts on **opposite** sides |

The STEVAL connector is on the lens side of its board, so its cable goes over the top edge and needs the opposite contact arrangement. Each modeled route is about 80 mm tip to tip, so a 50 mm cable is too short.

**Check the pinout of each camera against the board before powering it.** These models cover mechanical fit only.

## Fit Notes

None of these parts has been test-printed. Print one plate and check the camera on it first. Dimensions come from:

- **Raspberry Pi cameras:** official mechanical drawings. Component heights are partly estimated.
- **Arducam B0242:** the drawing for its sister board, the B0249. The cable connector is assumed to be on the back of the board.
- **STEVAL-66GYMAI1:** the outline is from ST's [data brief](https://www.st.com/resource/en/data_brief/steval-66gymai.pdf). Hole, lens and connector positions were measured from its photo, so expect a few tenths of a millimeter of error. If a board does not line up, adjust `open_st_x`, `open_st_y` or `stand_st` in the plate.

The IMX477 is spaced so that its 6 mm lens (up to Ø30 × 31 mm) stays out of the neighboring camera's horizontal view. A longer lens may appear in it.

![Camera plate](camera-plate.png)
