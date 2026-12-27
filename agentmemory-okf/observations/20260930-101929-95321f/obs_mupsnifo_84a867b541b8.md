---
type: FileRead
title: Read multiboard_gapfill.py docstring (first 60 lines)
description: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupsnifo_84a867b541b8
tags: ["gcode post-processing", "multiboard stacked prints", "separator layer insertion", "PrusaSlicer", "Cura", "M82/M83 extrusion modes", "Python stdlib", "fileread"]
timestamp: 2026-10-01T17:14:20.814997+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Read the first 60 lines of multiboard_gapfill.py, a Python post-processing script that inserts a sacrificial separator sheet between stacked 3D-printed objects in gcode to prevent the lower object's top surface from fusing to the upper object's bottom. The file is 702 lines total; only the docstring/usage section was retrieved. It supports automatic gap detection, stride-based, and explicit z-gap placement, handles both relative and absolute extrusion modes, and can be invoked as a CLI tool, PrusaSlicer/Cura post-processor, or imported library.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Total lines: 702, file size: 28428 bytes; output truncated at line 60
- Python 3.6+ stdlib-only standalone script and library (process_text(gcode_text, opts))
- Inserts a sacrificial separator layer into vertical air gaps between stacked objects in sliced gcode (PrusaSlicer or Cura output)
- Gap location methods: auto-detect (plane jump > 1.5x median spacing), --z-gap Z, --stride H
- Auto-detects main extruder; separator extruder chosen via --tool or interactive prompt
- Handles M83 relative E (verbatim copy) and M82/absolute E (rebased with G92 E0 ... G92 E<restore>)
- CLI options: --tool, --stride, --z-gap, --temp, --fan, --from-layer, --out, --analyze, --toolchange {T,M600,custom}, --custom-change, --dry-run
- Usable as PrusaSlicer post-processing script or Cura post-processing plugin wrapper

## Concepts
- gcode post-processing
- multiboard stacked prints
- separator layer insertion
- PrusaSlicer
- Cura
- M82/M83 extrusion modes
- Python stdlib

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
