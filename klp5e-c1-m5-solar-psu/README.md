# klp5e-c1-m5-solar-psu stages

One folder per step of the tiny solar power supply, used by Course 1 Module 5 and Activities
A5.1 and A5.2. Each stage is the project as it stood at the end of a lecture and the start of the
next one. Open the `.kicad_pro` file inside a stage folder in KiCad.

The three imported footprints live in `Libraries/footprints.pretty`, one footprint library for
the whole project. A footprint library is a folder whose name ends in `.pretty`; Chapter 6 of
the book explains why. In the lecture 5.2 video the folder is still called `footprints`, its old
name. KiCad loads it either way, and the library's nickname is `footprints` in both, so nothing
else changes.

| Stage | State |
|---|---|
| `00-libraries-waiting` | New project, the three part libraries not yet registered |
| `01-libraries-registered` | Symbol and footprint libraries registered |
| `02-annotated` | Symbols placed and annotated |
| `03-values-set` | Sixteen parts named and valued, no wires (the start of A5.1) |
| `04-schematic-complete` | Schematic fully wired |
| `04b-erc-clean` | Schematic wired and the electrical rules check clean |
| `05-parts-placed` | Footprints imported and placed on the board, no outline tightened yet |
| `06-outline-tightened` | Board outline shrunk to fit and its corners rounded |
| `07-routed` | Every connection except ground routed on the top layer |
| `08-drc-clean` | Ground pour and stitching via added; DRC reports 0 errors and 0 unconnected items |
| `09-silkscreen-done` | Reference designators resized and moved, text added on the silkscreen |
| `10-3d-models` | 3D models attached; the finished board (the worked solution for A5.2) |

## Correction (26 December 2026): SW1 and C2

**If you built this board from files downloaded before this date, don't connect a battery until
pin 3 of `SW1` is isolated from ground.** Pin 3 was wired to `GND`. Pin 1 is the switch's moving
contact and carries the battery's positive side, so moving the switch to OFF short-circuited the
battery. The ERC and DRC don't report this.

1. **`SW1`:** pin 3 now has a no-connect flag and is isolated from the ground pour.
2. **`C2`:** it is a polarised electrolytic, so it now uses the `C_Polarized` symbol and the
   `CP_Radial_D5.0mm_P2.00mm` footprint. The pads are in the same places as before. The positive
   (longer) lead goes in pad 1, on `OUT_P`.

Stages `04` to `10` are corrected, so they differ from the videos in these two places. To correct
your own copy, delete the `GND` symbol at pin 3 of `SW1`, place a no-connect flag there (`Q`),
update the board (`F8`), refill the zones (`B`) and run the DRC again.

Stage `04-schematic-complete` still has `Q1` pin 1 unconnected, on purpose: lecture 5.5 finds that
mistake with the ERC and fixes it. Compare your Activity A5.1 schematic with `04b-erc-clean`.
