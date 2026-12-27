---
type: FileRead
title: MultiboardGapFill.py Cura post-processing script header read
description: First 60 lines of /Volumes/projects/3D/Multiboard/MultiboardGapFill.py
resource: agentmemory://observation/obs_muprdn8h_ce94230204dc
tags: ["Cura post-processing script", "G-code modification", "Multiboard gap fill", "3D printing separator layer", "fileread"]
timestamp: 2026-10-01T16:38:40.861518+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Read the header of MultiboardGapFill.py, revealing a Cura 4.x-5.x post-processing script that prevents vertically stacked 3D printed objects from fusing by inserting a separator layer printed with a different extruder. The script validates its output and reverts to the original gcode if any problem is detected during re-parsing.

## Facts
- Path: /Volumes/projects/3D/Multiboard/MultiboardGapFill.py
- Cura post-processing script (Cura 4.x - 5.x), MIT license, copyright 2026 davec
- Inserts a separator layer into vertical air gaps between vertically stacked objects using a different extruder to prevent fusing
- Runs on sliced gcode just before saving; validates modified gcode and keeps original on any problem
- Settings include separator extruder, object stride, exact gap Z, separator temp, fan speed, and toolchange gcode
- Contains embedded engine core of multiboard_gapfill.py with fallback Logger and Script classes for standalone testing

## Concepts
- Cura post-processing script
- G-code modification
- Multiboard gap fill
- 3D printing separator layer

## Files
- `/Volumes/projects/3D/Multiboard/MultiboardGapFill.py`

_Importance: 4 · Confidence: 1_
