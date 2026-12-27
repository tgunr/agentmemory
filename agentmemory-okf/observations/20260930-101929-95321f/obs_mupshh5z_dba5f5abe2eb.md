---
type: FileRead
title: Read multiboard_gapfill.py lines 291-340
description: G-code stacked prints utility script
resource: agentmemory://observation/obs_mupshh5z_dba5f5abe2eb
tags: ["G-code processing", "Z-axis shifting", "M82 M83 absolute relative extrusion modes", "G92 re-anchoring", "extruder tool selection", "fileread"]
timestamp: 2026-10-01T17:09:39.232993+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read a section of multiboard_gapfill.py containing core G-code block transformation functions. transform_block shifts Z coordinates by a delta while keeping extrusion streams intact, supporting both absolute and relative extrusion modes. shift_block_z raises existing blocks above inserted separators. ask_tool provides interactive tool selection with a non-interactive fallback error.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- File is 702 lines, 28428 bytes; read was truncated at line 340
- Function ask_tool(default, label, cfg) prompts interactively for extruder/tool number, accepts [Tt]?\d+ regex, raises FillError on EOFError when no default
- Function transform_block(block_lines, dz) copies a donor block shifted up by dz, preserves E stream verbatim, handles M83 relative and M82 absolute with G92 re-anchor, skips M73 lines, adjusts Z comments and Z parameters
- Function shift_block_z(block_lines, dz) Z-shifts an existing block with E untouched, used to raise material above an inserted separator in contiguous/stride mode

## Concepts
- G-code processing
- Z-axis shifting
- M82 M83 absolute relative extrusion modes
- G92 re-anchoring
- extruder tool selection

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
