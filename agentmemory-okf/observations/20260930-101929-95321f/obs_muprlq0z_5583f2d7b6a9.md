---
type: FileRead
title: Read multiboard_gapfill.py header/docstring
description: First 30 of 702 lines of stacked-prints gapfill script
resource: agentmemory://observation/obs_muprlq0z_5583f2d7b6a9
tags: ["gcode post-processing", "stacked prints", "separator layer", "PrusaSlicer", "Cura", "fileread"]
timestamp: 2026-10-01T16:44:57.727687+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The file is the core script of the gcode-stacked-prints skill. Its docstring explains it inserts a sacrificial separator sheet into the air gap between stacked objects, supporting three gap-location strategies and two extrusion modes. Only first 30 lines were read; remainder truncated.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py (702 lines, 28417 bytes)
- Purpose: insert a separator layer into vertical air gap between stacked objects in sliced gcode (PrusaSlicer or Cura output)
- Gap location modes (checked in order): auto-detect missing plane; --z-gap Z (shift if occupied); --stride H object pitch
- Separator printed with a different extruder than main; main extruder auto-detected, separator chosen via --tool or prompt
- Supports M83 relative E (PrusaSlicer XL) and M82 absolute E (Cura) modes

## Concepts
- gcode post-processing
- stacked prints
- separator layer
- PrusaSlicer
- Cura

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
