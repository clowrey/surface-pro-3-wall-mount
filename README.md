# Surface Pro 3 wall mount

A slim, 3D-printed wall mount for the Microsoft Surface Pro 3 (model 1631), in portrait. A frame closes in all four sides of the tablet, no fasteners show from the front, and the charging wire comes straight out of the wall beside the plug.

**Status: work in progress, not yet printed or tested.** The locking screws were reworked on 2026-12-29 and the strength estimates are being redone, so the parts may still change. The STEP and 3MF files are newer than `source/` and the pictures.

Thickness, buttons, speakers and the plug's length were measured on one tablet with calipers. The vents and the plug's front-to-back thickness were scaled from photos. Measure yours before printing.

| Assembled | Exploded |
|---|---|
| ![Assembled mount](docs/assembled.png) | ![Exploded view: frame, tablet, wall plate and bottom screws](docs/exploded.png) |

## What it is

- **Wall plate** (blue): screwed to the wall, and carries the tablet's weight.
- **Frame** (gray): goes on a few millimeters too high, then slides down behind eight hooks on each side and one along the top. Three screws from underneath thread into brass inserts in the frame. Their tips push up against the wall plate, which holds the frame down in its hooks.
- 17.3 mm deep, 213.3 x 312.8 mm.
- Both speakers are open. Air notches run down the sides, with slots at the top and bottom.
- Paperclip holes reach the power button (right side) and volume buttons (top). The headset jack is covered.

## Files

| Folder | Contents |
|---|---|
| `print/` | 3MF files, one part per plate |
| `step/` | STEP files of each part, and of the assembly with the tablet, plug and screws for reference |
| `source/` | The design's source, in Partdown (3D Builds) |

## Printing

Designed for glass fiber nylon (PA6-GF) on a Bambu Lab H2D. The frame needs a bed of at least 313 mm on its long side, plus the brim.

- 0.2 mm layers, 5 walls, 100% infill
- 5 mm brim, no supports
- Wall plate: wall side down. Frame: front down.
- On the H2D, use one nozzle, with the long side along the 325 mm direction

## Hardware

- 9 countersunk wall screws, 4 x 40 mm, with anchors to suit the wall
- 3 countersunk M3 x 12 screws
- 3 brass heat-set inserts, M3 x 4 mm long x 5 mm outside

## Installing

1. Melt the three inserts into the frame from the inside, until they sit against the rim.
2. Hold the wall plate level and mark the nine screw holes. The middle three can go in a stud.
3. Drill a 16 mm hole for the wire, centered 67 mm left of the middle and 12 mm above the frame's bottom edge. The plate has an arc that marks it. Check for pipes and wiring first.
4. Bring the charger's low-voltage wire through. Keep the power brick out of the wall, put a stop on the wire so it can't slip back, and check your local code.
5. Screw the plate to the wall, plug in the tablet, and stand it on the plate with the charging edge down. **Keep a hand on it: nothing holds it until the frame is on.**
6. Put the frame on a few millimeters high and slide it down until it stops.
7. Drive the three M3 screws in from underneath until they're snug. To take the frame off, remove them and slide it up.

## Strength

Computer estimates for damp PA6-GF are being redone for the new screws. The first ones, on a slightly earlier shape, missed their goals: safety factors were about 2.5 for the tablet pushed outward at 5x its weight (goal 3), 1.1 to 1.3 for a 6 to 10 kg pull at one spot (goal 2), and 0.8 for a 4 kg pull on a single hook (goal 2). Under 1 means it could crack at that load.

It should hold the 0.8 kg tablet, but it isn't meant to take a hard pull. The wall screws and anchors, heat, and years of load were not checked. Have someone qualified check the design before you use it, and don't hang it where it could fall on someone.

An old tablet battery can swell. Check that the screen isn't lifting before you mount it, and look again from time to time.

---

Not affiliated with Microsoft. Surface is a trademark of Microsoft.
