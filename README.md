# Surface Pro 3 wall mount

A slim, 3D-printed wall mount for the Microsoft Surface Pro 3 (model 1631), in portrait. A frame closes in all four sides of the tablet, no fasteners show from the front, and the charging wire comes straight out of the wall beside the plug.

**Status: designed, not yet printed or tested.** The tablet's outside size is Microsoft's. The positions of the buttons, speakers, vents and charging plug were scaled from photos, to about 1.5 mm. Measure yours before printing.

| Assembled | Exploded |
|---|---|
| ![Assembled mount](docs/assembled.png) | ![Exploded view: frame, tablet, wall plate and bottom screws](docs/exploded.png) |

## What it is

- **Wall plate** (blue): screwed to the wall, and carries the tablet's weight.
- **Frame** (gray): goes on 3.5 mm too high, then slides down behind eight hooks on each side and one along the top. Three screws from underneath lock it.
- 16.8 mm deep, 213.3 x 310.9 mm.
- Both speakers are open. Air notches run down the sides, with slots at the top and bottom.
- Paperclip holes reach the power button (right side) and volume buttons (top). The headset jack is covered.

## Files

| Folder | Contents |
|---|---|
| `print/` | 3MF files, one part per plate |
| `step/` | STEP files of each part, and of the assembly with the tablet, plug and screws for reference |
| `source/` | The design's source, in Partdown (3D Builds) |

## Printing

Designed for glass fiber nylon (PA6-GF) on a Bambu Lab H2D. The frame needs a bed of at least 311 mm on its long side, plus the brim.

- 0.2 mm layers, 5 walls, 100% infill, about 304 g for both parts
- 5 mm brim, no supports
- Wall plate: wall side down. Frame: front down.
- On the H2D, use one nozzle, with the long side along the 325 mm direction

## Hardware

- 9 countersunk wall screws, 4 x 40 mm, with anchors to suit the wall
- 3 countersunk M3 x 12 screws, which cut their own thread in the plastic

## Installing

1. Hold the wall plate level and mark the nine screw holes. The middle three can go in a stud.
2. Drill a 16 mm hole for the wire, centered 67 mm left of the middle and 11 mm above the frame's bottom edge. The plate has an arc that marks it. Check for pipes and wiring first.
3. Bring the charger's low-voltage wire through. Keep the power brick out of the wall, put a stop on the wire so it can't slip back, and check your local code.
4. Screw the plate to the wall, plug in the tablet, and stand it on the plate with the charging edge down. **Keep a hand on it: nothing holds it until the frame is on.**
5. Put the frame on 3.5 mm high and slide it down until it stops.
6. Drive the three M3 screws in from underneath. Don't overtighten them.

## Strength

These are computer estimates for damp PA6-GF, not measurements. A safety factor under 1 means it could crack at that load.

| Load | Safety factor | Goal | Meets goal |
|---|---|---|---|
| Tablet pushing outward at 5x its weight | 3.5 | 3 | Yes |
| 60 N (6 kg) pull at one spot on the side | 1.03 | 2 | No |
| 100 N (10 kg) pull at one spot on the bottom | 1.1 | 2 | No |
| 108 N (11 kg) pushing down, held by the middle screws only | 2.0 | 3 | No |
| 40 N (4 kg) pull on a single hook | 0.84 | 2 | No |

It should hold the 0.8 kg tablet, but it isn't meant to take a hard pull. The wall screws and anchors, heat, and years of load were not checked. Have someone qualified check the design before you use it, and don't hang it where it could fall on someone.

An old tablet battery can swell. Check that the screen isn't lifting before you mount it, and look again from time to time.

---

Not affiliated with Microsoft. Surface is a trademark of Microsoft.
