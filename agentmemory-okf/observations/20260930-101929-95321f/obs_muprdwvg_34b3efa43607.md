---
type: CommandRun
title: G-code tool extruder mismatch error in multiboard_gapfill
description: --tool 4 rejected because it matches the main extruder T4 at Z=6.2
resource: agentmemory://observation/obs_muprdwvg_34b3efa43607
tags: ["G-code tool changes", "multiboard_gapfill", "extruder numbering 0-based vs 1-based", "slicer filament_settings_id", "commandrun"]
timestamp: 2026-10-01T16:38:53.353607+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The user inspected tool changes in a Multiboard G-code file and confirmed T4 (0-based) appears at multiple layers. Running multiboard_gapfill.py with --tool 4 failed because the separator extruder must differ from the main extruder, which is also T4. This exposes the 0-based G-code tool indexing versus 1-based slicer UI extruder numbering and the constraint that the gap-fill separator cannot use the same extruder as the primary print tool.

## Facts
- G-code file: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Tool changes found at lines 2214, 2266, 2284, all using T4 (0-based index)
- filament_settings_id lists 5 extruders in 1-based slicer UI numbering
- multiboard_gapfill.py /tmp/toolnum_check.gcode --tool 4 exited with code 1
- ERROR: separator extruder T4 is the same as the main extruder T4 at Z=6.2 - a different extruder is required

## Concepts
- G-code tool changes
- multiboard_gapfill
- extruder numbering 0-based vs 1-based
- slicer filament_settings_id

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`
- `/tmp/toolnum_check.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
