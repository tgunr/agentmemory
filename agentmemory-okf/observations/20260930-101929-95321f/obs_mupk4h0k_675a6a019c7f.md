---
type: FileRead
title: Read separator-layer script header and docstring
description: sed lines 28-46 of MultiboardGapFill.py
resource: agentmemory://observation/obs_mupk4h0k_675a6a019c7f
tags: ["gcode post-processing", "separator layer", "stacked 3D prints", "sacrificial support", "PrusaSlicer", "Cura", "fileread"]
timestamp: 2026-10-01T13:15:35.399621+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Read lines 28-46 of MultiboardGapFill.py, which document a gcode post-processing tool that inserts a copy of a lower object's top layer into the air gap between stacked 3D prints, printed with a different extruder as a sacrificial separator sheet. The output includes configuration notes for fan speed and toolchange, plus a safety guarantee that invalid output falls back to the original gcode.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py
- Lines 28-46 contain header comments and the module docstring describing a tool that inserts a sacrificial separator layer into vertical air gaps between stacked objects in sliced gcode
- Fan speed option: 0 leaves fan control alone; 1-255 forces part fan during the separator layer
- Toolchange supports T command (multi-extruder), M600 (filament change/MMU), or custom gcode
- Modified gcode is validated by re-parsing; on any problem the error is logged and the ORIGINAL gcode is kept

## Concepts
- gcode post-processing
- separator layer
- stacked 3D prints
- sacrificial support
- PrusaSlicer
- Cura

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`

_Importance: 3 · Confidence: 1_
