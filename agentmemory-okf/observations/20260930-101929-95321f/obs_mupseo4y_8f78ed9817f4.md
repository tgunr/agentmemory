---
type: FileRead
title: Read multiboard_gapfill.py lines 263-312
description: Python script for G-code stacked prints gap filling
resource: agentmemory://observation/obs_mupseo4y_8f78ed9817f4
tags: ["G-code processing", "3D printing extruder configuration", "M82 M83 extrusion modes", "Python script", "fileread"]
timestamp: 2026-10-01T17:07:28.302553+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Read a middle section of a Python G-code processing script used for stacked/multiboard 3D printing. The excerpt contains helper functions for extruder labeling, tool table display, temperature lookup, interactive tool selection, and the start of transform_block which handles block shifting with M82/M83 extrusion mode support. The file is larger than the excerpt, so further reading is needed at offset 313.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 702 lines total, 28438 bytes
- Read offset 263, limit 50, covering lines 263-312; truncated, continue at offset 313
- tool_label(cfg, t) returns 'T%d (=physical extruder %d, %s)' using filament_settings_id names
- tool_table(cfg) lists extruders with names and colours from config
- default_temp_for(cfg, tool) returns temperature or first_layer_temperature for a tool index
- ask_tool(default, label, cfg) interactively prompts for a tool number, accepts e.g. 4 or T4, raises FillError on EOF
- transform_block(docstring): copies donor block shifted up dz, E stream verbatim; supports M83 relative deltas and M82 absolute streams with G92 re-anchor

## Concepts
- G-code processing
- 3D printing extruder configuration
- M82 M83 extrusion modes
- Python script

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
