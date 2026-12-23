# BeagleBone AI-64 Dual-Camera Case

A variation of the [BeagleBone AI-64 enclosed case](../beaglebone-ai-64-case/README.md) with a snap-on front hood that holds two Raspberry Pi Camera Module 2 (IMX219) boards, modeled in [SolidCraft](https://solidcraft.io).
Both ribbon cables leave the board's `CSI0` and `CSI1` connectors through notches in the tray, fold once inside the hood, and plug into the cameras without a twist.

> **Not tested yet:** neither this case nor its [camera modules](camera-modules/README.md) has been printed or test-fitted. Fit was only checked in CAD. Print the hood or one camera plate first and check your cameras on it.

![BeagleBone AI-64 dual-camera case](bbai64-dualcam-case.png)

To use other cameras (IMX477, STEVAL-66GYMAI1, Camera Module 3, HQ Camera), print a [swappable camera module](camera-modules/README.md) instead of the hood.

## Files

| File | Description |
|---|---|
| `bbai64-dualcam-case-bottom.sc` / `.stl` / `.step` | Bottom tray with two CSI cable notches and lower hood slots |
| `bbai64-dualcam-case-top.sc` / `.stl` / `.step` | Snap-on lid with upper hood slots |
| `bbai64-dualcam-hood.sc` / `.stl` / `.step` | Camera hood: standoffs, lens openings, 4 snap arms, intake vents |
| `imx219-camera-v2.sc` | Simplified Camera Module 2 reference model (not printed) |
| `bbai64-dualcam-assembly.sc` | Assembly with linked parts, board, cameras, screws, and both CSI ribbon cables |

The legs are unchanged: print [`bbai64-case-feet-x4.stl`](../beaglebone-ai-64-case/bbai64-case-feet-x4.stl) from the original case.

## Design

- **Envelope:** `110.5 × 112.2 × 55.5 mm` assembled. The hood adds `24 mm` in front and sits flush with the roof.
- **Cameras:** lenses `25.6 mm` apart and `33 mm` above the desk. That is as close to the connectors' own `24.7 mm` spacing as two 25 mm boards allow, so the cables run straight.
- **Cameras are mounted upside down.** The CSI connectors sit under the PCB, so an untwisted same-side-contact cable has to enter the camera from above. Rotate both images 180° in software (horizontal + vertical flip).
- **CSI cables:** modeled as SolidCraft ribbon routes (`CSI0 cable`, `CSI1 cable`), `16 × 0.2 mm`, `2.9 mm` bend radius, no twist and no edgewise bend. Each is about `79 mm` tip to tip including the ends inside the connectors, sized for a standard 80 mm cable.
- **Changes to the original case:** the front-left lid snap moved `12 mm` left because `CSI0` passes through its old position. The 29 front vents behind the hood were removed (13 tray, 16 lid); 13 new vents in the hood floor feed the tray vents that remain behind it.

![CSI cable routing](bbai64-dualcam-cables.png)

![Section through the CSI0 cable](bbai64-dualcam-section.png)

## Print and Assembly

- **Print orientation:** all STLs are already print-side down on `Z = 0`; the hood prints front face down. No supports.
- **Print settings:** PETG recommended, 0.2 mm layers, 4 walls, 15% infill.
- **Hardware:**
  - 4 × **M3 × 8 mm** socket head screws for the board
  - 8 × **M2 × 5 mm** socket head screws for the cameras (self-tapping into `1.9 mm` holes)
  - 2 × **80 mm, 15-pin (1.0 mm) to 22-pin (0.5 mm)** Pi Zero style camera cables, contacts on the same side at both ends

1. Plug the 22-pin ends into `CSI0` and `CSI1` under the board, contacts toward the PCB.
2. Lower the board into the tray with the cables in the front notches, screw it down, and snap on the lid.
3. Plug the 15-pin ends into the cameras, contacts toward the camera PCB. Screw the cameras into the hood with their connectors toward the roof.
4. Fold each cable down, then up and over the camera, and push the hood onto the case until all four arms click.

![Camera hood](bbai64-dualcam-hood.png)

## Sources

- Board geometry and CSI connector positions (`J13`, `J15`): [BeagleBone AI-64 hardware repository](https://openbeagle.org/beagleboard/beaglebone-ai-64)
- Camera geometry: [Camera Module 2 mechanical drawing](https://datasheets.raspberrypi.com/camera/camera-module-2-mechanical-drawing.pdf). Component heights are approximate, since the drawing does not give them.
