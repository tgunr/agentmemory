---
type: file_write
title: Wrote insert_gap_layer.py gap-filling G-code script
description: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py
resource: agentmemory://observation/obs_mupin81q_aa94a7e5c796
tags: ["PrusaSlicer G-code post-processing", "relative extrusion M83", "gap layer insertion", "file_write"]
timestamp: 2026-10-01T12:34:11.194162+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Python script was written to post-process PrusaSlicer G-code by inserting a duplicate of the lower object's top layer into the air gap between stacked objects, printed with a different tool as a separator sheet. The file was written, verified, and linted successfully, though Pyright flagged a possibly unbound variable "de" at line 94 that should be reviewed.

## Facts
- 13177 bytes written to insert_gap_layer.py
- File verified after write; parent directories created as needed
- Lint status ok with Pyright ERROR at line 94 column 13: "de" is possibly unbound [reportPossiblyUnboundVariable]
- Script detects gap planes between vertically stacked objects and inserts a sacrificial separator layer copied from the lower object's top layer, retooled to a different extruder
- Requires M83 relative extrusion mode; refuses M82 absolute-E G-code files

## Concepts
- PrusaSlicer G-code post-processing
- relative extrusion M83
- gap layer insertion

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`

_Importance: 5 · Confidence: 1_
