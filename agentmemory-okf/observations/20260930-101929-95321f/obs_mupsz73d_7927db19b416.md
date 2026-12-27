---
type: FileRead
title: Read multiboard_gapfill.py gcode post-processor script
description: Tool usage: read_file on /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupsz73d_7927db19b416
tags: ["gcode post-processing", "3D printing separator layer", "multiboard gap fill", "PrusaSlicer post-processing script", "Cura post-processing plugin", "fileread"]
timestamp: 2026-10-01T17:23:25.989840+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read the first 65 lines of multiboard_gapfill.py, a 702-line Python post-processor for 3D printing gcode. The script inserts a separator layer printed with a different extruder into the air gap between vertically stacked objects, preventing fusion between lower and upper objects. It supports multiple gap-location strategies, relative/absolute extrusion modes, and integrates with PrusaSlicer and Cura as a post-processing script.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- File size: 28428 bytes, total lines: 702, read truncated at lines 1-65
- Python 3.6+ stdlib-only script that inserts a sacrificial separator layer into vertical air gaps between stacked objects in sliced gcode (PrusaSlicer/Cura output)
- Gap detection: auto (plane jump > 1.5x median spacing), --z-gap Z exact plane with shift-up, or --stride H object pitch
- Supports M83 relative E (verbatim copy) and M82/absolute E (rebased with G92 E0 ... G92 E<restore>)
- CLI options: --tool N, --stride H, --z-gap Z, --temp S, --fan S, --from-layer Z, --out OUT, --dry-run, --analyze, --toolchange {T|M600|custom}, --custom-change
- Library API: from multiboard_gapfill import process_text; new_text, log = process_text(gcode_text, opts)
- Usable as post-processing script in PrusaSlicer (Output options) or Cura plugin; main extruder auto-detected from gcode, only separator extruder chosen

## Concepts
- gcode post-processing
- 3D printing separator layer
- multiboard gap fill
- PrusaSlicer post-processing script
- Cura post-processing plugin

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
