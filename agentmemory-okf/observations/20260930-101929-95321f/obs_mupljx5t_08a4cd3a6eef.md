---
type: FileRead
title: Read multiboard_gapfill.py lines 330-404
description: G-code gap-fill script for stacked prints
resource: agentmemory://observation/obs_mupljx5t_08a4cd3a6eef
tags: ["G-code post-processing", "Z-offset transformation", "E-extruder offset rebasing (G92 E0)", "multi-tool 3D printing separator layer", "fileread"]
timestamp: 2026-10-01T13:55:35.966169+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read a section of multiboard_gapfill.py showing functions that transform G-code blocks for gap-fill between stacked 3D prints. The code shifts Z parameters, rebases extruder E values with G92 E0, and inserts separator layers with temperature/tool-change handling for multi-material printing.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Read lines 330-404 of 709 total lines (offset 330, truncated)
- Code handles Z-shift of move lines via ZPARAM_RE and E-offset rebasing with G92 E0
- shift_block_z() Z-shifts a block without touching E, used for contiguous/stride mode separators
- build_insert() constructs separator layer insert: heats separator tool, tool change (M600/custom/T), fans, copies block with dz offset, rebases E, restores main tool temp
- Separator layer is a copy of the top layer at z_fill height with E rebase/restore around it

## Concepts
- G-code post-processing
- Z-offset transformation
- E-extruder offset rebasing (G92 E0)
- multi-tool 3D printing separator layer

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
