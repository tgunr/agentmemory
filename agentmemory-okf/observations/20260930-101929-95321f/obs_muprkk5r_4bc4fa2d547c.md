---
type: discovery
title: G-code toolchain inspection: only T4 used, 5-extruder filament table
description: Debugging multiboard gapfill script against a real 18m PETG print
resource: agentmemory://observation/obs_muprkk5r_4bc4fa2d547c
tags: ["G-code toolchange T-index", "multi-extruder filament mapping", "script version drift", "gapfill post-processing", "discovery"]
timestamp: 2026-10-01T16:44:03.466980+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The inspection reveals the print uses only extruder 5 (T4, Generic PETG) out of five configured extruders, with breakaway PLA on extruders 2/3 never invoked. Two script copies differ in size (29252 vs 28417 bytes), suggesting the share copy may be a modified or stripped variant that needs reconciliation with the skill copy.

## Facts
- G-code file: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Only toolchange token present is T4 (3 occurrences at lines 2214, 2266, 2284); T4 is 0-based index 4 = 5th extruder
- Filament table has 5 extruders (1-based): #1 Generic PETG, #2 Breakaway PLA, #3 Breakaway PLA, #4 Generic PETG, #5 Generic PETG
- T4 maps to extruder 5 (Generic PETG @XL 0.6); print uses only PETG, never Breakaway PLA or extruders 1/4
- Skill copy /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py is 29252 bytes (Oct 1 08:59)
- Share copy /Volumes/projects/3D/Multiboard/multiboard_gapfill.py is 28417 bytes (Oct 1 11:34) — smaller and newer, possible divergent version
- Share dir also contains MultiboardGapFill.py (29252 bytes, Oct 1 08:59) matching skill copy size
- Two gapfill output gcodes exist: gapfill.gcode (1239620 bytes, 07:40) and gapfill-at-object-start.gcode (1239642 bytes, 08:58)

## Concepts
- G-code toolchange T-index
- multi-extruder filament mapping
- script version drift
- gapfill post-processing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`
- `/Volumes/projects/3D/Multiboard/multiboard_gapfill.py`
- `/Volumes/projects/3D/Multiboard/MultiboardGapFill.py`

_Importance: 5 · Confidence: 1_
