---
type: FileRead
title: Read gapfill tool-selection helpers in multiboard_gapfill.py
description: Inspecting lines 265-309 of a 702-line G-code post-processing script.
resource: agentmemory://observation/obs_mups0dyx_1b8523dbe97d
tags: ["G-code post-processing", "multi-board gapfill", "filament settings mapping", "extruder/tool selection", "interactive CLI input", "fileread"]
timestamp: 2026-10-01T16:56:21.937958+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The read covered helper functions for mapping tools to filament settings and temperatures and for interactive tool selection. These helpers are relevant to generating multi-board gap-fill G-code because they need to resolve which extruder/tool is the separator and what temperatures to use. The remaining file content, especially transform_block, still needs to be read for full behavior.

## Facts
- Read /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py from offset 265 with limit 45, returning lines 265-309 of 702; the file is 28438 bytes and the read is truncated with continuation at offset 310.
- tool_label(cfg, t) returns 'T%d (=physical extruder %d, %s)' using the t-th filament_settings_id name, defaulting to '?' when the tool index is out of range.
- tool_table(cfg) builds extruder rows from nozzle_diameter count, filament_settings_id names, and extruder_colour, formatting each as Extruder number, T number, name, and optional colour.
- default_temp_for(cfg, tool) checks temperature then first_layer_temperature lists and returns the value for that tool when present, otherwise None.
- ask_tool(default, label, cfg) prints available extruders, prompts for a tool number, accepts plain or T-prefixed integers, returns the default on empty input, and raises FillError on EOFError with a message to pass the separator extruder via --tool N.
- transform_block(block_lines, dz) is declared at line 309, but its body was not included in this read segment.

## Concepts
- G-code post-processing
- multi-board gapfill
- filament settings mapping
- extruder/tool selection
- interactive CLI input

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
