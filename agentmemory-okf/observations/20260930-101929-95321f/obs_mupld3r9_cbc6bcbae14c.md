---
type: CommandRun
title: G-code Z-hop analysis shows all 62 blocks have Z != layer Z
description: Terminal analysis of input.gcode and scanner verification in multiboard_gapfill.py
resource: agentmemory://observation/obs_mupld3r9_cbc6bcbae14c
tags: ["G-code parsing", "Z-hop detection", "layer change detection", "regex file scanning", "commandrun"]
timestamp: 2026-10-01T13:50:17.923401+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Python script parsed input.gcode by splitting on ;LAYER_CHANGE and reading ;Z comments, then checked whether each block's first G1 Z move differs from the layer Z. All 62 blocks showed Z-hop behavior, indicating the scanner likely misattributes Z-hop moves as layer Z values. A grep confirmed scan_layers keys on ;Z comments at lines 109 and 127 of multiboard_gapfill.py.

## Facts
- All 62 layer blocks in input.gcode contain a G1 Z-hop move before the layer Z target
- Block 0: layer Z=0.2, first Z move 0.437; Block 1: layer Z=0.4, first Z move 0.2; pattern repeats through block 4
- scan_layers sets cur['z'] from ;Z comment regex at line 109 of multiboard_gapfill.py
- A second cur['z'] assignment exists at line 127 using zm.group(1)
- Command ran in /tmp/multiboard with exit code 0

## Concepts
- G-code parsing
- Z-hop detection
- layer change detection
- regex file scanning

## Files
- `/tmp/multiboard/input.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
