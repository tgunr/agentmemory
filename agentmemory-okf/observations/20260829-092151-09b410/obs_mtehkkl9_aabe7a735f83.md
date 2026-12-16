---
type: file_write
title: Create G-code resume utility
description: Writing gcode_resume.py to /private/tmp/
resource: agentmemory://observation/obs_mtehkkl9_aabe7a735f83
tags: ["G-code parsing", "3D printing resume", "toolhead relocation", "extrusion management", "file_write"]
timestamp: 2026-08-29T14:38:57.595303+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 6
confidence: 1
---
# Summary

A new Python utility 'gcode_resume.py' was created to allow 3D prints to resume after failure. The script parses G-code to strip initial layers and provides functionality to shift the print position by relocating the nozzle at the resume Z-height.

## Facts
- The script modifies sliced G-code to resume printing at a specific Z height.
- It removes all startup/purge G-code and everything up to and including the specified start Z layer.
- Supports optional X/Y relocation of the toolhead at the resume point.
- Relocation requires both --x and --y to be provided together.
- Automatically handles E (extrusion) reset to 0 during relocation to prevent spurious extrusion.

## Concepts
- G-code parsing
- 3D printing resume
- toolhead relocation
- extrusion management

## Files
- `/private/tmp/gcode_resume.py`

_Importance: 6 · Confidence: 1_
