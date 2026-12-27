---
type: CommandRun
title: G-code gap fill script rejects duplicate separator tool
description: multiboard_gapfill.py run against /tmp/toolnum_check.gcode with --tool 4
resource: agentmemory://observation/obs_mupt9ado_1a197012ae89
tags: ["G-code post-processing", "stacked prints / multiboard", "tool index vs extruder number", "CLI argument validation", "commandrun"]
timestamp: 2026-10-01T17:31:16.809494+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The stacked-print gap-fill script was syntax-checked and then executed against a PETG G-code file using --tool 4. It failed because the separator tool T4 matched the main extruder T4 (both Extruder 5, Generic PETG @XL 0.6) at Z=6.2, requiring a different tool selection. The error clarified the distinction between --tool (T-index) and --extruder (slicer-style number).

## Facts
- Script syntax validated OK via ast.parse before execution
- Python script error: separator T4 (Extruder 5, Generic PETG @XL 0.6) is the same tool as the main extruder T4 at Z=6.2
- Error instructs to pick a different tool; --extruder N is slicer-style number, --tool N is T-index
- Source G-code copied from /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode to /tmp/toolnum_check.gcode
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Invoked as: python3 $SK /tmp/toolnum_check.gcode --tool 4 --out /tmp/x.gcode
- Outer echo exit_code=0 because echo succeeded after the Python script failed

## Concepts
- G-code post-processing
- stacked prints / multiboard
- tool index vs extruder number
- CLI argument validation

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/toolnum_check.gcode`
- `/tmp/x.gcode`

_Importance: 4 · Confidence: 1_
