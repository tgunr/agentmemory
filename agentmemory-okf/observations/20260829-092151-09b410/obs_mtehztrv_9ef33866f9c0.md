---
type: file_write
title: Wrote gcode_resume.py G-code resume utility
description: skill_manage write_file into 3d-printing skill
resource: agentmemory://observation/obs_mtehztrv_9ef33866f9c0
tags: ["G-code resume", "3D printing", "PrusaSlicer layer markers", "X/Y translation", "file_write"]
timestamp: 2026-08-29T14:50:49.335770+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

A Python script gcode_resume.py was written to the 3d-printing skill via skill_manage. It enables recovery of failed 3D prints by slicing out completed layers below a start Z height and optionally relocating the remaining print to a new X/Y position on the bed, while preserving necessary temperature commands.

## Facts
- File written to /Users/davec/.hermes/skills/productivity/3d-printing/scripts/gcode_resume.py
- Resumes a sliced G-code print above a user-specified Z height (--start STARTZ), removing all layers at or below that height
- Removes pre-print motion (startup, purge, intro travel, priming) but preserves heating commands M104/M109/M140/M190
- Forces M82 absolute extrusion at top; assumes PrusaSlicer G92 E0 handles per-layer E origin reset
- Optional --x/--y applies a rigid X/Y translation so the resumed print's first point lands at the given coordinates
- Detects layers via PrusaSlicer XL ;LAYER_CHANGE/;Z:, older PrusaSlicer ;LAYER:N, or fallback distinct G0/G1 Z travel
- Usage: gcode_resume.py INPUT.gcode --start STARTZ [--x X] [--y Y] [--out OUT.gcode]

## Concepts
- G-code resume
- 3D printing
- PrusaSlicer layer markers
- X/Y translation

## Files
- `/Users/davec/.hermes/skills/productivity/3d-printing/scripts/gcode_resume.py`

_Importance: 5 · Confidence: 1_
