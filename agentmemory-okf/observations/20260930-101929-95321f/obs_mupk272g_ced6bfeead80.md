---
type: CommandRun
title: Python script analyzes G-code layer Z-heights
description: Ran in /tmp/multiboard against d.gcode to map ;LAYER: markers to Z positions
resource: agentmemory://observation/obs_mupk272g_ced6bfeead80
tags: ["G-code layer parsing", "Z-height extraction", "3D printing slicer analysis", "commandrun"]
timestamp: 2026-10-01T13:13:49.380717+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A Python script parsed d.gcode to associate each ;LAYER: separator with its Z height by scanning the following lines for a G1 Z command. It found 97 total layers and printed Z-height ranges around layers 60-70 plus two separator neighborhoods, confirming the layer-height progression used for multiboard analysis.

## Facts
- Command ran in /tmp/multiboard, reading d.gcode
- Script finds ;LAYER: lines and extracts Z from next G1 Z command within 3 lines
- Total layers detected: 97
- Planes 60-70: line 424 Z=12.2 through line 507 Z=14.0
- First separator neighborhood (zs[29:34]): [6.0, 6.2, 6.4, 6.6, 6.8]
- Second separator neighborhood (zs[62:67]): [12.6, 12.8, 13.0, 13.2, 13.4]
- Exit code 0, no error

## Concepts
- G-code layer parsing
- Z-height extraction
- 3D printing slicer analysis

## Files
- `/tmp/multiboard/d.gcode`

_Importance: 4 · Confidence: 1_
