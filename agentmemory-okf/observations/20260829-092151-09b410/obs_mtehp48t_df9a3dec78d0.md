---
type: file_write
title: Write sample G-code file
description: Creating a PrusaSlicer generated G-code for testing
resource: agentmemory://observation/obs_mtehp48t_df9a3dec78d0
tags: ["G-code", "3D printing", "PrusaSlicer", "CNC programming", "file_write"]
timestamp: 2026-08-29T14:42:29.690679+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 3
confidence: 1
---
# Summary

A sample G-code file was written to /tmp/sample.gcode. This file contains standard PrusaSlicer commands including thermal setup, homing, and layer extrusion paths, likely for testing a G-code parser or simulator.

## Facts
- File contains heating commands (M104, M140, M109, M190)
- Includes homing (G28) and mesh leveling (G29) instructions
- Includes layer-specific extrusion movements (G1 commands)
- Generated content simulates 6 layers of 3D printing instructions

## Concepts
- G-code
- 3D printing
- PrusaSlicer
- CNC programming

## Files
- `/tmp/sample.gcode`

_Importance: 3 · Confidence: 1_
