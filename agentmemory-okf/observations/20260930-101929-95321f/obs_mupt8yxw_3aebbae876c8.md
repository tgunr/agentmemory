---
type: file_edit
title: Updated FillError message for duplicate tool check
description: multiboard_gapfill.py line 617 area
resource: agentmemory://observation/obs_mupt8yxw_3aebbae876c8
tags: ["gap fill validation", "G-code post-processing", "tool index vs extruder number", "extrusora vs índice de herramienta", "file_edit"]
timestamp: 2026-10-01T17:31:01.986595+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A patch edited multiboard_gapfill.py to improve the error message when the separator tool is the same as the main extruder tool. The old message referenced a slicer-style extruder number that was redundant; the new message clarifies the difference between --extruder N (slicer-style) and --tool N (T-index) to help users pick a different tool.

## Facts
- Modified file: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Changed FillError raised when sep_tool == main_tool during gap fill
- Old message referenced "Extruder %d = %s" with sep_tool + 1 and tool_label(args); removed those arguments
- New message clarifies "--extruder N is the slicer-style number, --tool N is the T-index"
- Patch applied successfully, lint status ok

## Concepts
- gap fill validation
- G-code post-processing
- tool index vs extruder number
- extrusora vs índice de herramienta

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
