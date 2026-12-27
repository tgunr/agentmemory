---
type: CommandRun
title: Validated new-style G-code gap fill and old-style regression
description: Ran multiboard_gapfill.py on /tmp/multiboard/input.gcode at Z=6.6
resource: agentmemory://observation/obs_muplm5fn_4df0ea02885c
tags: ["G-code post-processing", "gap filling", "layer duplication", "object shifting", "tool change", "regression test", "multiboard_gapfill.py", "commandrun"]
timestamp: 2026-10-01T13:57:20.000575+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

A G-code post-processing test compared a new gap-fill approach (duplicate the 6.2 top layer at 6.6 and shift the upper object up) against the old style (fill the existing 6.4 air gap). Both generated 48855-line, 63-layer outputs; the new-style result was verified, and the old-style output stayed byte-identical, confirming no regression.

## Facts
- New-style fill duplicates top layer Z=6.2 at Z=6.6 and shifts the upper object up by +0.2; 23361 layer blocks at/above 6.6 were shifted.
- Donor layer Z=6.2 is line 24660 with 151 extruding moves, dE=17.71, types Perimeter and External perimeter.
- Fill layer Z=6.6 uses +0.4 shift with relative E verbatim; inserted 420 lines at line 25075, including a T4 to T1 toolchange at temp 230 then back to T4.
- Result: 48855 lines (420 added), 63 layers (was 62); gap66.gcode written and verified Z=6.6 plane present exactly once with extrusion.
- Old-style command without --z-gap filled the existing 6.4 air gap and produced r1.gcode byte-identical to input_gapfill.gcode (R1 regression OK).
- Security scan flagged 4 non-build files deleted within 20s as mass deletion and auto-approved by smart approval.

## Concepts
- G-code post-processing
- gap filling
- layer duplication
- object shifting
- tool change
- regression test
- multiboard_gapfill.py

## Files
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/gap66.gcode`
- `/tmp/multiboard/r1.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 6 · Confidence: 1_
