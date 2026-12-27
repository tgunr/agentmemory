---
type: file_write
title: gcode-stack-analyze.py written
description: /private/tmp/multiboard/gcode-stack-analyze.py
resource: agentmemory://observation/obs_mupiiee6_4e614386540a
tags: ["G-code parsing", "PrusaSlicer", "stacked-object gap detection", "Python script", "file_write"]
timestamp: 2026-10-01T12:30:26.141288+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Python analysis script was created to probe PrusaSlicer G-code for gaps in stacked-object prints. It parses layer changes, Z values, extrusion moves, and tool changes to produce per-layer tables and per-Z-group summaries, flagging candidate gaps where a Z group has near-zero extrusion between taller groups.

## Facts
- Python script written to probe PrusaSlicer gcode for stacked-object gaps
- Parses ;LAYER_CHANGE and ;Z: boundaries to compute per-layer extrusion volume, XY bounding box, tool changes, and TYPE sequences
- Groups layers by Z value and identifies candidate gaps where a low-extrusion Z group is sandwiched between taller groups
- 4060 bytes written, directories created, verified: true, lint status: ok

## Concepts
- G-code parsing
- PrusaSlicer
- stacked-object gap detection
- Python script

## Files
- `/private/tmp/multiboard/gcode-stack-analyze.py`

_Importance: 5 · Confidence: 1_
