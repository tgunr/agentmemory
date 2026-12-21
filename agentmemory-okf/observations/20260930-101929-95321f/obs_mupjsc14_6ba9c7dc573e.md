---
type: file_write
title: multiboard_gapfill.py: gcode separator layer inserter for stacked objects
description: Python stdlib script that inserts sacrificial separator sheets into vertical air gaps between stacked objects in sliced gcode
resource: agentmemory://observation/obs_mupjsc14_6ba9c7dc573e
tags: ["gcode post-processing", "3D printing slicer", "separator layer insertion", "multiboard printing", "extruder toolchange", "M82 M83 extrusion modes", "file_write"]
timestamp: 2026-10-01T13:06:09.236096+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

A Python script was written to insert sacrificial separator layers between stacked objects in sliced gcode. It addresses the problem where slicers leave a one-layer air gap causing lower and upper objects to fuse. The tool auto-detects gaps or uses user-specified Z/stride, copies the donor top layer with a different extruder, handles relative and absolute extrusion modes, and supports PrusaSlicer/Cura integration plus library use.

## Facts
- Detects gaps via missing plane between consecutive layer planes (plane jump > 1.5x median spacing)
- Supports three gap location methods: auto-detect, --z-gap Z, and --stride H for user-specified object pitch
- Copies lower object's top layer into gap using a different extruder; main extruder auto-detected from gcode
- Handles M83 relative extrusion (PrusaSlicer XL, E deltas copied verbatim) and M82/absolute extrusion (Cura default, block rebased with G92 E0 ... G92 E<restore>)
- CLI options include --tool, --stride, --z-gap, --temp, --fan, --from-layer, --out, --analyze, --toolchange, --custom-change, --dry-run
- Tool change modes: T (Prusa XL default), M600 (filament change prompt), or custom gcode with {tool} placeholder
- Usable standalone (Python 3.6+ stdlib only), PrusaSlicer post-processing script, Cura plugin wrapper, or library via process_text(gcode_text, tool=1)
- Output defaults to INPUT_gapfill.gcode and never overwrites input file

## Concepts
- gcode post-processing
- 3D printing slicer
- separator layer insertion
- multiboard printing
- extruder toolchange
- M82 M83 extrusion modes

## Files
- `multiboard_gapfill.py`

_Importance: 6 · Confidence: 1_
