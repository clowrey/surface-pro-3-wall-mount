# Surface Pro 3 wall mount

A slim, 3D-printed wall mount for the Microsoft Surface Pro 3 (model 1631), in portrait. A frame closes in all four sides of the tablet, no fasteners show from the front, and the charging wire comes straight out of the wall beside the plug.

**Status: first test prints. Not yet in use on a wall.**

Thickness, buttons and the plug's length were measured on one tablet with calipers. The camera, speakers and touch button were measured in a sharp photo, corrected for its angle. The vents and the plug's front-to-back thickness were scaled from photos. Measure yours before printing.

![The mount on a wall, with a family dashboard on the tablet](docs/on-the-wall.jpg)

It turns an old Surface Pro 3 into an always-on wall display: a family calendar and chore board, a Home Assistant dashboard, a photo frame. (These are renders, and the dashboard shows made-up names and events.)

| From the side | Exploded |
|---|---|
| ![Close-up of the slim frame and its hooks](docs/side.jpg) | ![Exploded view: frame, tablet, wall plate, inserts and screws](docs/exploded.jpg) |

**Is the wire hole above the tablet instead?** [plug-on-top/](plug-on-top/README.md) is the same mount turned over, with its lock screws in the top edge.

## What it is

- **Wall plate** (blue): screwed to the wall, and carries the tablet's weight.
- **Frame** (gray): goes on 2.6 mm too high, then slides down behind eight hooks on each side and one along the top. Two screws from underneath, near the sides, thread into brass inserts in the frame. Their tips push up against the wall plate, which is meant to hold the frame down in its hooks. Each side hook has a rounded groove and each tooth of the frame a matching ridge, so tightening the screws centers the frame.
- About 0.5 mm of play on each side of the tablet. The frame and wall plate of versions before December 29, 2026, 6 PM don't fit these: print both.
- 17.3 mm deep, 213.3 x 312.8 mm.
- The black border that stays visible is equally wide on all four sides (11.6 mm), with a small dip around the Windows button. The front camera stays clear.
- Five round holes over each speaker. Air notches run down the sides, with small slots at the top and bottom.
- Three printed push buttons reach the power button (right side) and both ends of the volume rocker (top). They stick out about 1.2 mm. There is also a frame with small paperclip holes instead. The headset jack is covered.

### Push buttons or paperclip holes

`push_buttons` at the top of `source/main.asm.txt` picks the version: 1 for push buttons, 0 for paperclip holes. In 3D Builds it is a slider. Both versions are in `print/` and `step/`.

The buttons go in from the inside of the frame until two tiny ridges click through the opening. A wider foot keeps them from coming out at the front. How far the tablet's own buttons stand out (0.4 mm) was read from a photo, so **print the buttons first and try them**: if one rattles or stays pressed, change `longer` in `source/button.part.txt`.

## Files

| Folder | Contents |
|---|---|
| `print/` | 3MF files, one part per plate |
| `step/` | STEP files of each part, lying as it prints (print side down, long side front to back), and of the assembly with the tablet, plug and screws for reference |
| `source/` | The design's source, in Partdown (3D Builds) |

## Printing

The files in `print/` are Bambu Studio projects for the H2D with a 0.4 mm nozzle and PA6-GF (glass fiber nylon). Each part is centered with its long side front to back, where either print head can reach all of it.

| | Wall plate | Frame |
|---|---|---|
| File | `surface-pro-3-plate.3mf` | `surface-pro-3-surround.3mf`, or `surface-pro-3-surround-paperclip-holes.3mf` |
| Face down | Wall side | Front |
| Size on the bed | 213.3 x 297.5 mm | 213.3 x 312.8 mm |
| Sliced (estimate) | 172 g, 5.6 h | 101 g, 4.2 h |

- `surface-pro-3-buttons.3mf`: the three push buttons, foot down. Under 1 g, about 20 minutes
- 0.2 mm layers, 5 walls, 100% infill
- 3 mm brim: the most that fits front to back on the H2D's 320 mm deep bed
- No supports: the locks slope 45 degrees, the air slots close to a point, and only the round tops of small holes are left
- On another printer, the frame needs a bed of at least 313 mm on its long side, plus the brim

## Hardware

- 9 countersunk wall screws, 4 x 40 mm, with anchors to suit the wall
- 2 countersunk M3 x 12 screws
- 2 brass heat-set inserts, M3 x 4 mm long x 5 mm outside

## Installing

1. Melt the two inserts into the frame from the inside, until they sit against the rim.
2. Hold the wall plate level and mark the nine screw holes. The middle three can go in a stud.
3. Drill a 16 mm hole for the wire, centered 67 mm left of the middle (for a cord that leaves to the left) and 12 mm above the frame's bottom edge. The plate has an arc that marks it. Check for pipes and wiring first.
4. Bring the charger's low-voltage wire through. Keep the power brick out of the wall, put a stop on the wire so it can't slip back, and check your local code.
5. Screw the plate to the wall, plug in the tablet, and stand it on the plate with the charging edge down. **Keep a hand on it: nothing holds it until the frame is on.**
6. With push buttons, click the three into the frame from the inside: the longer one on the right side, the two shorter ones on top.
7. Put the frame on about 3 mm high and slide it down until it stops.
8. Drive the two M3 screws in from underneath until just snug. **Don't crank them down**, because that can crack the plastic. To take the frame off, remove them and slide it up.

## Strength

These are computer estimates for damp PA6-GF, not measurements. They simplify how the round ridges sit in their grooves. A safety factor under 1 means it could crack at that load.

| Load | Safety factor | Goal | Meets goal |
|---|---|---|---|
| Tablet pushing outward at 5x its weight | 5.7 | 3 | Yes |
| Lock screws pushing on the wall plate, 50 N (5 kg) each | 3.4 | 2 | Yes |
| Lock screws snug (20 N each) | 4.3 | 2 | Yes |
| 60 N (6 kg) pull at one spot on the side | 1.50 | 2 | No |
| 100 N (10 kg) pull at one spot on the bottom | 0.63 | 2 | No |
| 108 N (11 kg) pushing down, held by the middle wall screws only | 2.02 | 3 | No |
| 40 N (4 kg) pull on a single hook | 0.87 | 2 | No |

It should hold the 0.8 kg tablet, but it isn't meant to take a hard pull, least of all outward at the middle of the bottom edge, where nothing holds the frame. The wall screws and anchors, the grip of the inserts, heat, and years of load were not checked. Have someone qualified check the design before you use it, and don't hang it where it could fall on someone.

An old tablet battery can swell. Check that the screen isn't lifting before you mount it, and look again from time to time.

---

## License

[GPL-3.0](LICENSE). You can use, change, share and sell it, as long as you pass on the same license and the source.

Not affiliated with Microsoft. Surface is a trademark of Microsoft.
