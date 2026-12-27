---
type: FileRead
title: Read gap-fill donor logic in multiboard_gapfill.py
description: Lines 596-625 of G-code stacked prints gap filler script
resource: agentmemory://observation/obs_mupt4xeg_ab6f48148c96
tags: ["G-code gap filling", "donor layer selection", "extruder tool management", "multiboard_gapfill.py", "fileread"]
timestamp: 2026-10-01T17:27:53.362281+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Read lines 596-625 of multiboard_gapfill.py, revealing the gap-fill donor selection and validation logic. The code computes output separation height, locates the donor layer block at the specified Z, checks for sufficient extrusion, identifies the active extruder tool, and rejects configurations where the separator shares the main tool. This is part of a stacked-print gap-filling utility for G-code post-processing.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 752 total lines, 30914 bytes
- Computes z_fill as separation input plus count of shift planes below it times median stride, rounded to 3 decimals
- Selects source block by --from-layer option or donor field, raising FillError if no block matches or if Z is ambiguous
- Validates donor layer extrusion (de <= 0.5 raises FillError) before using as gap-fill source
- Detects active T command at insert point, defaulting to T0 and logging a note if none found
- Raises FillError if separator tool equals main extruder tool at the donor Z height

## Concepts
- G-code gap filling
- donor layer selection
- extruder tool management
- multiboard_gapfill.py

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
