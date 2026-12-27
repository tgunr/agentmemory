---
type: FileRead
title: Read multiboard gapfill preview and separator selection logic
description: Lines 506-545 of a 702-line Python G-code gapfill script
resource: agentmemory://observation/obs_muprg8kr_d234b59a2d3e
tags: ["G-code postprocessing", "multi-board gap filling", "layer Z shifts", "extruder and tool detection", "block-based line rewriting", "Python scripting", "fileread"]
timestamp: 2026-10-01T16:40:41.832434+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The read covered the gap-fill script's preview and separator selection logic, showing how it auto-detects the main extruder, prompts or receives a separator tool, and plans Z shifts for gap-filled blocks. This is useful for understanding the script's block and line rewriting behavior and for continuing the read at offset 546.

## Facts
- Read lines 506-545 of /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py; the file has 702 lines and 28,417 bytes, and the read was truncated with continuation at offset 546.
- The section builds a main-extruder preview: z_first comes from opts.from_layer or gap_list[0]['donor']; it finds blocks with Z matching z_first within 1e-3 and uses active_tool(lines, first_src[0]['end']), defaulting to tool 0 if none is found; it logs "main extruder (auto-detected): T%d".
- It parses config and tool-change suffix before choosing the separator extruder; with no --tool in non-interactive mode it raises FillError requiring --tool N or an interactive prompt, otherwise it suggests a nozzle index different from the preview tool.
- It builds a separator Z-shift plan from gap_list entries whose sep_in and shift are present; line_map maps original line indexes to replacement lines for whole blocks shifted by shift_block_z.
- For shifted blocks, dz sums med values for shift planes within 1e-6 below the block Z; it raises FillError if no layer block exists at the donor Z ("no layer block at Z=%s (donor layer)").

## Concepts
- G-code postprocessing
- multi-board gap filling
- layer Z shifts
- extruder and tool detection
- block-based line rewriting
- Python scripting

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
