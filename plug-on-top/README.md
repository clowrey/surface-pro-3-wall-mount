# Surface Pro 3 wall mount, plug on top

The same mount turned over: the tablet hangs upright with its charging edge on top, for a wire that comes out of the wall above the middle of the tablet instead of below it.

**Status: new, not printed yet, and not strength-tested.** The fit was only checked in the 3D model.

![The reversed mount on a wall](../docs/plug-on-top-on-the-wall.jpg)

| From above | Exploded |
|---|---|
| ![The two lock screws in the top edge](../docs/plug-on-top-top.jpg) | ![Exploded view: frame, tablet, wall plate, inserts and screws](../docs/plug-on-top-exploded.jpg) |

## What is different

- **The tablet is turned 180 degrees.** The Windows button is on top, the power button low on the left, and the volume buttons and headset jack at the bottom. Turn the picture in the tablet's display settings if it doesn't turn by itself.
- **The lock screws pull.** Two M3 screws go straight down through the top edge into brass inserts in the wall plate, and pull the frame down into its hooks. Nothing pushes against the tablet's side of the mount anymore.
- **The frame still slides down to lock**, so its weight and the tablet's keep it in the hooks, also without the screws.
- **The tablet sits in the frame.** It goes in from behind first, and both are hung together.
- **Top edge:** one hook along the whole width, in an unbroken wall 4 mm thick. Nine hooks on each side, one more than before.
- **Bottom edge:** 5 mm slim instead of 16.5 mm. Four small teeth are meant to keep it from being pulled away from the wall. Their pockets are cut from below, so the front and 1.3 mm of the wall stay in one piece.
- 213.3 x 310.6 mm, 17.3 mm deep. **The wall plates and frames of the two mounts don't fit each other.**

`push_buttons` at the top of `source/main.asm.txt` picks push buttons or paperclip holes, as on the other mount.

## Printing

Bambu Studio projects for the H2D with a 0.4 mm nozzle and PA6-GF: 0.2 mm layers, 5 walls, 100% infill, 3 mm brim, no supports.

| | Wall plate | Frame |
|---|---|---|
| File | `surface-pro-3-plug-on-top-plate.3mf` | `surface-pro-3-plug-on-top-surround.3mf`, or `...-surround-paperclip-holes.3mf` |
| Face down | Wall side | Front |
| Size on the bed | 213.3 x 305.9 mm | 213.3 x 310.6 mm |
| Sliced (estimate) | 167 g, 5.6 h | 94 g, 3.9 h |

`surface-pro-3-plug-on-top-buttons.3mf` has the three push buttons. The two for the volume are longer than on the other mount.

## Hardware

- 9 countersunk wall screws, 4 x 40 mm, with anchors to suit the wall
- 2 countersunk M3 x 12 screws, no longer: their tips end above the tablet
- 2 brass heat-set inserts, M3 x 6 mm long x 5 mm outside

## Installing

1. Melt the two inserts from above into the blocks at the top of the wall plate, until they are 0.2 mm below the surface.
2. Hold the wall plate level and mark the nine screw holes. The middle three can go in a stud.
3. Drill a 16 mm hole for the wire, centered 67 mm right of the middle and 6.5 mm below the plate's top edge, which is 11 mm below the top of the finished frame. The round notch in the plate marks it. Check for pipes and wiring first.
4. Bring the charger's low-voltage wire through, with enough slack to hold the tablet in front of the wall. Keep the power brick out of the wall, put a stop on the wire so it can't slip back, and check your local code.
5. Screw the plate to the wall. Click the push buttons into the frame from the inside: the longest one on the left side, the two others at the bottom.
6. Lay the tablet into the frame from behind, charging edge at the wide end, and plug it in with the wire leaving to the right, seen from the front. **From here on keep a hold of it.**
7. Hang the frame with the tablet in it about 3 mm high, push it to the wall, and slide it down until it stops.
8. Drive the two M3 screws in from above until just snug. **Don't crank them down.** To take it off, remove them, hold the tablet and the frame, and slide both up.

Have someone qualified check the design before you use it, and don't hang it where it could fall on someone. The numbers in the main [README](../README.md#strength) are for the other mount.
