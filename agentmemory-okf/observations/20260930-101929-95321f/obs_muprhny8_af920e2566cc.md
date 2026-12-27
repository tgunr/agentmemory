---
type: FileRead
title: Read multiboard_gapfill.py lines 265-279
description: Viewing tool_label and tool_table helper functions in a G-code multi-board gap-fill script
resource: agentmemory://observation/obs_muprhny8_af920e2566cc
tags: ["G-code generation", "Python helper functions", "multi-board gap-fill", "filament/tool mapping", "config parsing", "fileread"]
timestamp: 2026-10-01T16:41:48.412261+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The agent inspected helper functions that map tool indices to filament names and extruder colors for a multi-board gap-fill G-code script. This is relevant for understanding how per-tool metadata is formatted and presented in the script's output.

## Facts
- File is a Python script at /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 702 total lines, 28417 bytes.
- tool_label(cfg, t) builds a label like 'T%d (=physical extruder %d, %s)' using filament_settings_id names from config, defaulting to '?' when the tool index is out of range.
- tool_table(cfg) builds a table of rows 'T%d: name (colour)' using filament_settings_id, extruder_colour, and nozzle_diameter config lists, iterating to max(len(nozzle_diameter), len(names), 1).
- Both functions rely on config_str_list and config_list helpers to extract settings from the config object.
- Read was limited to lines 265-279; next chunk should start at offset 280.

## Concepts
- G-code generation
- Python helper functions
- multi-board gap-fill
- filament/tool mapping
- config parsing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
