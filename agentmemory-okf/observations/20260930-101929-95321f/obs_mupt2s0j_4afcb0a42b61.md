---
type: CommandRun
title: Tested multiboard_gapfill.py --tool vs --extruder flag behavior
description: Ran gap-fill script on PETG multiboard G-code to compare tool numbering modes
resource: agentmemory://observation/obs_mupt2s0j_4afcb0a42b61
tags: ["G-code gap filling", "multiboard 3D printing", "extruder/tool numbering", "toolchange", "commandrun"]
timestamp: 2026-10-01T17:26:13.071388+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran multiboard_gapfill.py twice on a copied G-code file to distinguish --tool (direct tool number) from --extruder (extruder index offset). The --tool 4 invocation failed because T4 was both main and separator extruder, while --extruder 4 correctly selected T3 as separator and produced a valid gap-fill operation with toolchange T4->T3 at temp 240.

## Facts
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Source G-code copied to /tmp/toolnum_check.gcode from /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- --tool 4 failed with ERROR: separator T4 same as main extruder T4 at Z=6.2, exit=1
- --extruder 4 succeeded: main extruder T4 (Extruder 5), separator T3 (Extruder 4), exit=0
- Gap fill below Z=6.2, fill layer Z=6.4 (shift +0.2), donor layer line 24579 with 150 extruding moves, dE=17.67
- Toolchange T4 -> T3 (temp 240) then back to T4, insert at line 24986 (412 lines), verify plane Z=6.4 present exactly once with extrusion: True
- Security scan flagged CRITICAL mass file deletion (4 non-build files deleted within 20s) but auto-approved

## Concepts
- G-code gap filling
- multiboard 3D printing
- extruder/tool numbering
- toolchange

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/toolnum_check.gcode`
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
