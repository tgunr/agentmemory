---
type: CommandRun
title: multiboard_gapfill.py regression and tool-numbering tests
description: Validation run after clarifying --tool (T-index) vs --extruder (slicer number)
resource: agentmemory://observation/obs_muptb8nf_fd000be7f555
tags: ["tool numbering T-index vs slicer extruder number", "regression test", "gcode multiboard gapfill", "commandrun"]
timestamp: 2026-10-01T17:32:47.880155+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Tests confirm the clarified tool numbering works: --tool uses T-index, --extruder uses slicer 1-based numbers, and equal separator/main is refused with an explanatory message. Regression on input.gcode remains byte-identical, z-gap variant verifies, and single-extruder synth files correctly reject T1 as out of range.

## Facts
- Script syntax parses OK
- --tool 4 on file whose main extruder is T4 now refuses with clear error: separator equals main extruder
- --extruder 4 maps to separator T3 while main auto-detects T4, insert at line 24986, verify plane Z=6.4 present exactly once with extrusion True
- Regression --tool 1 on input.gcode is byte-identical to input_gapfill.gcode
- --z-gap 6.6 verify reports plane Z=6.6 present exactly once with extrusion True
- synth_abs.gcode and synth_gapped.gcode only contain Extruder 1 (T0), so --tool 1 (T1) correctly errors "separator tool T1 is outside this file"
- Overall exit code 1 due to the two expected separator-out-of-range errors on single-extruder synth files

## Concepts
- tool numbering T-index vs slicer extruder number
- regression test
- gcode multiboard gapfill

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/input_gapfill.gcode`

_Importance: 5 · Confidence: 1_
