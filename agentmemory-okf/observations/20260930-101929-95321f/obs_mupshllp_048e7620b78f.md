---
type: FileRead
title: Read multiboard_gapfill.py lines 550-614
description: Python script for 3D printer G-code gap filling / multiboard assembly
resource: agentmemory://observation/obs_mupshllp_048e7620b78f
tags: ["G-code gap filling", "multiboard 3D printing", "donor layer extrusion validation", "build_insert", "fileread"]
timestamp: 2026-10-01T17:09:44.984892+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Observed a read of multiboard_gapfill.py showing the gap insertion builder logic. The script iterates gap_list, resolves source donor blocks at a given Z, checks extruder separation requirements, and calls build_insert to generate G-code blocks that are later spliced into the output line stream. This is core logic for stacked-print gap filling in a multiboard 3D printing workflow.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- File has 702 total lines, 28428 bytes; read showed lines 550-614 (truncated)
- Code builds per-gap insertions combining a donor layer block and a main tool move
- Computes fill Z as sep_in plus cumulative stride shifts from shift_planes below the gap
- Validates donor layer exists, is unambiguous, and has extrusion (de > 0.5), raising FillError otherwise
- Raises FillError if separator extruder equals main extruder at the insertion Z
- Calls build_insert(lines, src, z_fill, sep_tool, main_tool, temp, fan, toolchange, custom_change, suffix, relative, main_temp)
- Logs donor layer stats, fill layer shift, toolchange mode, and insertion line for each gap
- Output assembly extends lines with insertions at mapped line indices

## Concepts
- G-code gap filling
- multiboard 3D printing
- donor layer extrusion validation
- build_insert

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
