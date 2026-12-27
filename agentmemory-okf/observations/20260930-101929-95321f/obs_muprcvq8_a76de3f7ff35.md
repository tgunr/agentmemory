---
type: FileRead
title: Read multiboard_gapfill.py lines 500-549
description: Python script for G-code gap filling in multi-board stacked prints
resource: agentmemory://observation/obs_muprcvq8_a76de3f7ff35
tags: ["G-code processing", "3D printing multi-material", "Z-axis shifting", "Python scripting", "stacked prints", "gcode-stacked-prints", "fileread"]
timestamp: 2026-10-01T16:38:05.207925+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read the middle section of multiboard_gapfill.py, revealing core logic for gap-filling in stacked 3D prints. The code handles tool auto-detection, separator extruder selection (CLI or interactive), and Z-shift planning that moves layer blocks above specified planes. This is part of a multi-material printing workflow where separators are placed between objects and Z coordinates are adjusted accordingly.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Total lines: 702; read offset 500, limit 50 (lines 500-549)
- Code raises FillError when no gap found and no --stride given
- Main extruder auto-detected from donor layer block at Z
- Separator extruder selected via --tool flag or interactive prompt (ask_tool)
- Z-shift plan uses sep_in planes from gaps with shift=True
- Layer blocks at/above shift planes are shifted up by dz using shift_block_z
- line_map maps original line indices to replacement shifted lines
- Logs shift amount and count of affected layer blocks

## Concepts
- G-code processing
- 3D printing multi-material
- Z-axis shifting
- Python scripting
- stacked prints
- gcode-stacked-prints

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
