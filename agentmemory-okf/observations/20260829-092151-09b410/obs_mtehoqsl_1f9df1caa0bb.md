---
type: file_write
title: Create G-code resume script
description: Implementation of gcode_resume.py
resource: agentmemory://observation/obs_mtehoqsl_1f9df1caa0bb
tags: ["G-code manipulation", "3D printing", "Absolute extrusion (M82)", "Coordinate transformation", "file_write"]
timestamp: 2026-08-29T14:42:12.259242+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 6
confidence: 1
---
# Summary

Created a Python utility to facilitate restarting failed 3D prints. The tool allows a user to skip the initial layers of a G-code file and optionally shift the print to a new coordinate on the bed, ensuring correct extrusion synchronization.

## Facts
- The script modifies G-code to resume prints at a specific Z height.
- It supports optional X/Y relocation of the resumed print portion.
- It preserves temperature commands (M104/M109/M140/M190) but removes startup/purge movements.
- Enforces absolute extrusion (M82) and resyncs E register using G92 to prevent extrusion blobs.
- Uses ;LAYER: markers or Z-axis movement detection to identify layers.

## Concepts
- G-code manipulation
- 3D printing
- Absolute extrusion (M82)
- Coordinate transformation

## Files
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`

_Importance: 6 · Confidence: 1_
