---
type: CommandRun
title: G-code file inspection: no ;LAYER: markers found, 1.02M lines
description: Python script scanned XLIS-sliced G-code for layer markers and Z heights
resource: agentmemory://observation/obs_mtehrcmi_3aeceae16637
tags: ["G-code parsing", "layer height / Z height mapping", "slicer comment markers (;LAYER:)", "3D printing slicing", "Python regex analysis", "commandrun"]
timestamp: 2026-08-29T14:44:13.863615+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 4
confidence: 1
---
# Summary

The agent inspected a 23.89 MB slotted G-code file (Paint Cones, 0.6 mm nozzle, 0.2 mm layer, PETG/PLA, XLIS, 4h36m) to map Z heights to line numbers, likely to locate a specific feature at Z=0.87. Detection of layers via the ;LAYER: comment convention returned zero results, so an alternative heuristic (tracking monotonically increasing G0/G1 Z moves, or a different comment convention) is required. Homing/probing G-codes were also not present in the first 200 lines.

## Facts
- File: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode
- total_lines = 1,022,138; size = 23.89 MB
- num_layers_detected = 0 — file contains no ;LAYER: comment markers, so the layer-detection regex approach failed
- startup_first_Z = (line 3473, Z=5.0) — first Z move before any layer marker
- has_G28 = False and has_G29 = False within the first 200 lines (no homing/bed-leveling parse found there)
- Script ran from /tmp, exit_code 0

## Concepts
- G-code parsing
- layer height / Z height mapping
- slicer comment markers (;LAYER:)
- 3D printing slicing
- Python regex analysis

## Files
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`

_Importance: 4 · Confidence: 1_
