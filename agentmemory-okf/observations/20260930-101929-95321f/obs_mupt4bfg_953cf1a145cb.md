---
type: CommandRun
title: Tested multiboard_gapfill.py with --tool and --extruder flags
description: Verified tool conflict rejection and successful gap-fill insertion on PETG G-code
resource: agentmemory://observation/obs_mupt4bfg_953cf1a145cb
tags: ["G-code gap fill insertion", "multiboard 3D printing", "tool change T4 -> T3 -> T4", "gcode-stacked-prints", "commandrun"]
timestamp: 2026-10-01T17:27:24.889505+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran multiboard_gapfill.py against a PETG multiboard G-code file to validate two CLI behaviors: --tool 4 correctly refused because the separator tool matched the main extruder, while --extruder 4 (T3) successfully inserted a gap-fill layer at Z=6.4 with a tool change T4→T3→T4, producing 63 layers from 62 and adding 412 lines.

## Facts
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Source G-code: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode copied to /tmp/toolnum_check.gcode
- --tool 4 rejected (exit=1): separator T4 equals main extruder T4 (Extruder 5, Generic PETG @XL 0.6) at Z=6.2
- --extruder 4 succeeded (exit=0): mapped to T3 (Extruder 4), inserted gap-fill layer at Z=6.4 (shift +0.2 from Z=6.2)
- Output: 48722 lines (412 added), 63 layers (was 62), toolchange T4 -> T3 -> T4 at temp 240
- Temporary test files removed after verification
- Command auto-approved despite security flag for mass file deletion (3 non-build files deleted within 20s)

## Concepts
- G-code gap fill insertion
- multiboard 3D printing
- tool change T4 -> T3 -> T4
- gcode-stacked-prints

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/toolnum_check.gcode`
- `/tmp/toolnum_test.gcode`

_Importance: 5 · Confidence: 1_
