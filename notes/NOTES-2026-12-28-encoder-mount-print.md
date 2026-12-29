# NOTES 2026-12-28 — AUDACITY: corner encoder mounts need reprinting; bad prints on the Bambu A1

Machine: AI session (Claude) on HankRearden. Continues notes/NOTES-2026-12-25-x1001-ad2-power-cycle.md
(which runs through 12-27). Incremental crash-guard note.

## Status (user)
- 132 M1 (corner left back) MA3: replacement encoder AND its pinion gear ordered (they are epoxied
  together). User has no connector small enough to bench-test the old encoder.
- The 3D-printed encoder holders on BOTH back corner wheels are broken -> reprint.
- Prints are failing: first layer ragged, later layers coming loose.

## Files
- HankRearden ...\Robotics\X-Labs\Mars Rover\3D Printing CAD\Encoder mount.STL (2018-09-01) and
  Encoder mount.3mf (saved 2026-12-28, Bambu Studio 02.08.02.61).
- Photo: ...\Robotics\X-Labs\Mars Rover\AUDACITY\IMAGES\3D Print Failure.JPG

## Slicer settings READ FROM THE 3MF (Metadata/project_settings.config; no need to copy by hand)
- Printer Bambu Lab A1, 0.4 mm stainless nozzle; process "0.20mm Standard @BBL A1"; filament
  "Generic PLA @BBL A1" (flow 0.98, max vol speed 12 mm3/s, PA off); Textured PEI plate.
- Nozzle 220 C (first layer 220), bed 65 C (first layer 65). First layer 0.2 mm, 0.5 mm wide,
  50 mm/s, accel 500. Fan off layer 1, then 60-80 %. Walls 2, infill 15 % grid, top 5 / bottom 3.
- Brim auto (5 mm), supports OFF, prime tower on (single filament, so unused).
- Verdict: stock Bambu PLA defaults, nothing odd. The settings are not the likely cause.

## Part geometry (STL, read-only analysis)
- 60.0 x 27.9 x 54.5 mm, 9128 triangles, clean mesh. A C-shaped bracket: two flanges joined by a
  side wall with the large hole.
- 3MF orientation = AS IN THE STL: bottom flange on the bed (~907 mm2 first layer), 54.5 mm tall.
  The TOP flange's underside (z 44.9, ~367 mm2) is then an unsupported overhang with supports OFF
  -> it would print in mid-air = loose layers / spaghetti.
- The PHOTO shows a different orientation: the side wall (big hole, chamfered corner) on the bed.
  That outer face is ONE flat plane of 1866 mm2 (the largest face) = the best orientation; no
  supports needed.
- CORRECTION (user): the part was AUTO-ROTATED onto its back (side wall down, flanges up), as in
  the photo -- NOT printed as the unsupported C. The overhang worry above does not apply.
  (On the rover that "back" is actually the top.)
- Photo: right part of the first layer looks OK, left part ragged / hairy / lifted = a first-layer
  ADHESION problem (plate, nozzle height, filament), not the model.

## Plate prep (user)
- Plate washed twice with soap + water, towel dried (will redo with paper towel). A glue stick has
  been applied EVERY print.
- AI: Bambu's textured PEI needs NO glue for PLA; uneven glue in the texture is a likely cause of a
  patchy, ragged first layer. NEXT: wash, NO glue, print again and watch the first layer.

## Print without glue (clean plate) = FAILED, ran on to a bird's nest (user)
- User's read: first layer laid down too fast, strand not adhering / drawn too thin.
- Filament stored in plastic bags with a mesh bag of desiccant beads.
- AI: 50 mm/s first layer (105 infill) is Bambu's normal A1 speed and works when extrusion and nozzle
  height are right; a "too thin" strand points first at UNDER-EXTRUSION (partial clog, damp
  filament) or the nozzle sitting too high. NEXT: extrusion test from the printer screen (heat
  220 C, extrude, look at the strand); slower first layer only after that.

## Extrusion test at 220 C (user)
- No pops, crackles, steam, bubbles or froth; smooth flow, glossy surface -> filament NOT damp.
- Strand looks thinner than 0.4 mm (eye estimate; a free-hanging strand stretches under its own
  weight, so not conclusive).
- User: unloading, purging and reloading the filament. AI: look at the unloaded tip (chewed /
  ground flats = extruder slipping; a fat blob = heat creep) and check the spool turns freely.

## Reload (user)
- Unloaded tip clean (no chewing, no blob); spool pulls off easily. Extruder grip + filament path OK.
- NEXT (tests the user's "too fast" idea, one change only): Bambu Studio Process > Speed,
  Initial layer 50 -> 20 mm/s, Initial layer infill 105 -> 30 mm/s; reslice, print, watch layer 1.

## Slow first layer (20 / 30 mm/s) (user)
- Filament really is generic PLA.
- First layer looked promising; fell apart when layer 2 started at full speed -> killed.
- Bambu Studio shows the 20 / 30 values in RED (likely just "changed from the preset").
- Other layers: outer wall 200, inner wall 300, small perimeters 50 %, sparse infill 270, internal
  solid 250, vertical shell 80 %, top surface 200 mm/s.
- AI: those speeds are already capped by the filament's Max volumetric speed 12 mm3/s (0.2 x 0.45
  line = ~133 mm/s). Slow ok / fast bad = the hotend can't melt generic PLA that fast (or a
  partial clog) -> thin, weak lines. NEXT, one change: Max volumetric speed 12 -> 6 mm3/s (caps
  every layer at ~65-70 mm/s), keep the slow first layer.

## Max volumetric 6 + slow first layer (user)
- After layer 1-2, ONE small spot (smaller than the small holes) stood higher; ridges piled up there
  and tripped the extrusion -> killed.
- First layer is NOT solid: "a gauzy fabric" (lines not fused into each other).
- Purge strands smooth and round, nothing flattened or irregular -> a hard clog is unlikely.
- AI: gauzy = lines not squished = nozzle effectively too HIGH or too little plastic. The A1 sets
  nozzle height itself (nozzle touches the plate); NO Z offset setting exists in the project
  (checked the 3mf). Things that fool it: plastic on the nozzle tip, the hotend not fully latched,
  crumbs under the plate (also fits the single high spot).
- NEXT: inspection, no printing -- crumbs under the plate / on the magnetic bed, nozzle tip
  (hot), hotend latch; close-up of the gauzy layer (round separate strands = too high; flat thin
  ribbons = under-extrusion). Cold pull only if those are clean.

## Inspection (user) + close-up photo
- No crumbs on the bed or the plate.
- At 220 C the nozzle slowly oozes; the strand thins and drips under its own weight (normal-ish for
  PLA, not diagnostic).
- Close-up ...\AUDACITY\IMAGES\3D Print lacy layer.jpg: perimeters OK, but the first-layer infill
  lines are thin and broken with the plate showing through = UNDER-EXTRUSION (not just nozzle height).
- Hotend swap FAILED: following the videos, the hotend would NOT lift out at the "easily lifts out"
  step. Dark residue on the nozzle tip. Something RUBBERY behind the hotend (the silicone sock was
  removed earlier, so not the sock).
- Printer = hand-me-down Bambu Lab A1, unknown history.
- AI theory (unproven): a "blob" -- PLA that LEAKED out around the nozzle/heater block has coated
  the back of the hotend (warm PLA feels rubbery). That would glue the hotend in place AND send
  plastic out the leak instead of the nozzle = the under-extruded first layer. Next session: with
  the printer OFF and cold, light + look behind the hotend; soften (~180-200 C) and pick it away
  with tweezers / brass brush; check the heater and thermistor wires for damage before taking the
  heater apart.

## CLOSE-OUT (2026-12-28)
### RECAP
1. 132 M1 MA3 + its pinion (epoxied together) on order. Both back-corner 3D-printed encoder holders
   broken -> reprint needed.
2. Prints fail on the hand-me-down Bambu A1. Settings read from the 3mf = stock Bambu PLA defaults
   (no need to copy settings by hand). Best orientation = on its back (big flat side wall down,
   1866 mm2), as auto-rotate does.
3. Ruled out: plate dirt / glue (washed, no glue), damp filament (clean purge), extruder / spool
   (clean tip, free spool), crumbs under the plate. Slower first layer (20/30) + max volumetric
   6 mm3/s helped layer 1 a little but not enough.
4. Evidence points at the HOTEND: under-extruded first layer, residue on the tip, rubbery mass
   behind it, hotend stuck in place.
### NEXT
- A1 hotend: inspect / clear the suspected leak blob, then remove the hotend; replace if damaged.
- Then reprint the encoder mount (keep 20/30 first layer; try max volumetric back up to 8-12).
- After the new MA3 arrives: fit it, tune 132 (both motors), read back.
- Optional: test the old MA3 by back-probing its plugged-in connector with a pin.
