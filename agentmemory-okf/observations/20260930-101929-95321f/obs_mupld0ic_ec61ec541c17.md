---
type: CommandRun
title: GCODE layer Z-mismatch detected between comment and move
description: Parsed input.gcode in /tmp/multiboard comparing ;Z: comments to G1 Z moves
resource: agentmemory://observation/obs_mupld0ic_ec61ec541c17
tags: ["GCODE parsing", "layer change detection", "Z-height validation", "3D printing G-code", "commandrun"]
timestamp: 2026-10-01T13:50:13.711738+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Python one-liner was run to validate GCODE layer Z-heights by matching ;LAYER_CHANGE blocks to their ;Z: comments and the first G1 Z move within each segment. It found a mismatch in block 0 where the layer-change comment says Z=0.2 but the first dedicated Z move goes to Z=3.5, indicating the comment height does not correspond to the actual Z travel in that block.

## Facts
- Python script scanned input.gcode for ;LAYER_CHANGE blocks and ;Z: comments
- Compared comment Z values against first pure G1 Z move (no X/Y, with F) in each block segment
- Block 0 at line 2335: comment Z = 0.2, first G1 Z move = 3.5
- Exit code 0, no error output

## Concepts
- GCODE parsing
- layer change detection
- Z-height validation
- 3D printing G-code

## Files
- `/tmp/multiboard/input.gcode`

_Importance: 5 · Confidence: 1_
