---
type: CommandRun
title: Inserted gap fill layer into G-code via insert_gap_layer.py
description: Ran in /tmp/multiboard; output re-analyzed with gcode-stack-analyze.py
resource: agentmemory://observation/obs_mupiogdb_499b205d7d68
tags: ["G-code gap filling / layer insertion", "3D printing tool change", "gcode-stack-analyze.py", "commandrun"]
timestamp: 2026-10-01T12:35:08.636794+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran insert_gap_layer.py on input.gcode to insert a gap fill layer between planes Z=6.2 and Z=6.6 with a tool change T4 -> T1 -> T4 at separator temp 230. The script produced input_gapfill.gcode with 48855 lines (420 added) and 63 layers. Re-analysis confirmed the inserted Z=6.40 layer and correct tool assignments on adjacent layers.

## Facts
- Command: python3 /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py input.gcode --main-tool 4 --tool 1
- Gap detected: planes 6.2 -> 6.6 (median height 0.2)
- Donor layer: Z=6.2 (line 24660, 151 extruding moves, dE=17.71, types Perimeter/External perimeter)
- Fill layer inserted: Z=6.4 (shift +0.2)
- Toolchange: T4 -> T1 (separator temp 230), then back to T4
- Insert at line 25075, 420 lines added
- Wrote input_gapfill.gcode: 48855 lines total, 63 layers (was 62)
- Exit code: 0
- Re-analysis confirms Z=6.20 layer carries tool T1 and Z=6.40 layer carries tool T4

## Concepts
- G-code gap filling / layer insertion
- 3D printing tool change
- gcode-stack-analyze.py

## Files
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`
- `/tmp/multiboard/gcode-stack-analyze.py`

_Importance: 5 · Confidence: 1_
