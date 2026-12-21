---
type: file_write
title: Wrote gcode-resume.md documentation to 3d-printing skill
description: skill_manage write_file action at /Users/davec/.hermes/skills/productivity/3d-printing/references/gcode-resume.md
resource: agentmemory://observation/obs_mtehztqh_3695e43d66d9
tags: ["gcode parsing", "PrusaSlicer layer markers", "3D printing gcode", "layer change detection", "file_write"]
timestamp: 2026-08-29T14:50:49.286135+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

skill_manage wrote a markdown reference file describing PrusaSlicer gcode layer-marker formats, a real-world bug where a naive ;LAYER:/G1 Z detector misidentifies startup Z clearance moves as layer 1, and evidence from a 23.9 MB Prusa XL multi-material gcode file. It also documents CLI behavior for --start layer snapping and --x/--y rigid relocation. This matters because it captures the root cause and fix context for gcode_resume.py layer detection.

## Facts
- File references/gcode-resume.md written to skill "3d-printing" documenting gcode_resume.py
- Documents two PrusaSlicer layer-marker formats: legacy ;LAYER:N plus G0/G1 Z travel, and 2.9+/XL ;LAYER_CHANGE with ;Z:, ;HEIGHT:, ;BEFORE_LAYER_CHANGE, ;AFTER_LAYER_CHANGE
- Real-file evidence from Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode: 1,022,138 lines / 23.9 MB, Prusa XL 5-tool, 288 ;LAYER_CHANGE markers
- Bug: detector keyed only to ;LAYER: with strict G1 Z regex grabs startup G0 Z5 clearance as "layer 1", corrupting XL files
- CLI: --start snaps up to next layer boundary (layers at/under cut); --x/--y mandatory together for rigid X/Y shift; heating M-codes kept, G28/probe/purge dropped
- Layer Z sequence example: 0.2, 0.4, 0.6, 0.8, 0.98, 1.0, 1.2… with 0.18–0.2 step; each layer self-resets extruder via G92 E0.0

## Concepts
- gcode parsing
- PrusaSlicer layer markers
- 3D printing gcode
- layer change detection

## Files
- `references/gcode-resume.md`

_Importance: 5 · Confidence: 1_
