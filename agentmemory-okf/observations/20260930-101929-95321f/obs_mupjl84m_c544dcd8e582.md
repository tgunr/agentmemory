---
type: file_edit
title: Refactor donor layer detection in multiboard_gapfill.py
description: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupjl84m_c544dcd8e582
tags: ["Python refactoring", "G-code post-processing", "multi-extruder tool selection", "file_edit"]
timestamp: 2026-10-01T13:00:37.547900+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The patch restructures multiboard_gapfill.py so donor layer validation and main extruder detection happen per-gap inside the insertion loop rather than once at startup. A preview step detects the main extruder at the first gap to suggest a different separator extruder to the user. This enables different donor layers per gap and validates separator/main tool separation at each insertion point.

## Facts
- Patched file: multiboard_gapfill.py
- Moved donor layer + main tool detection from top-level into the per-gap insertion loop
- Added a "main tool preview" section at top that auto-detects the main extruder at the first gap for the separator tool suggestion prompt
- Renamed top-level main_tool variable to preview_tool
- Separator extruder suggestion now excludes preview_tool instead of main_tool
- Per-gap loop now validates donor layer, detects main_tool at insert_at, and errors if sep_tool equals main_tool
- Removed top-level variables relative, e0, main_temp, temp

## Concepts
- Python refactoring
- G-code post-processing
- multi-extruder tool selection

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
