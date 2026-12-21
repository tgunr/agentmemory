---
type: CommandRun
title: Generated and verified resumed/relocated G-code for print cone
description: Used gcode_resume.py with start Z=0.87 and relocation -8,-9 on a PETG/PLA cone file
resource: agentmemory://observation/obs_mtehvfmt_3778e7c1375d
tags: ["G-code resumption", "layer boundary handling", "toolpath relocation", "wipe start", "PETG/PLA printing", "commandrun"]
timestamp: 2026-08-29T14:47:24.384346+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

The command generated two resumed G-code variants and inspected the layer boundary to confirm the cut starts at Z=0.98 instead of including the Z=0.8 layer. It also confirmed that the relocation variant begins its wipe/toolpath at the commanded -8,-9 offset, which matters for safely continuing the print without moving into the original unrelocated path.

## Facts
- Command ran in /Users/davec/hermes-knowledge/scripts and produced /tmp/cones_r1.gcode (resume only) and /tmp/cones_r2.gcode (resume with X=-8.00 Y=-9.00) from /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode.
- Both resumes started at Z=0.98 and cut through layer Z=0.8, removing 3% of the file / 28685 lines; relocation was disabled for r1 and set to -8.0,-9.0 for r2.
- Verification of /tmp/cones_r2.gcode showed the first ;LAYER_CHANGE block begins with ;Z:0.98, ;HEIGHT:0.18, ;BEFORE_LAYER_CHANGE, then a ;WIPE_START and G1 F19200 moves beginning at X-8.0000 Y-9.0000 E-.021 and subsequent coordinates such as X-7.7400 Y-8.7050 and X-9.2780 Y-7.9810.
- The original boundary around lines 28674-28696 ended layer Z=0.8 near X218.372 Y262.112, included M204 P2500, ;LAYER_CHANGE with ;Z:0.98 and ;HEIGHT:0.18, ;BEFORE_LAYER_CHANGE, G92 E0.0, and a wipe-start region.
- The resumed file head includes temperature/retraction setup, M82 absolute extrusion, then the same ;LAYER_CHANGE ;Z:0.98 ;HEIGHT:0.18 block and wipe-start moves near X221.497 Y260.413 and back to X218.116 Y262.093.

## Concepts
- G-code resumption
- layer boundary handling
- toolpath relocation
- wipe start
- PETG/PLA printing

## Files
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`
- `/tmp/cones_r1.gcode`
- `/tmp/cones_r2.gcode`
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`

_Importance: 5 · Confidence: 1_
