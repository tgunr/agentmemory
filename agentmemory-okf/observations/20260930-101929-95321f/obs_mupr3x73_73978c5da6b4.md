---
type: FileRead
title: Read multiboard_gapfill.py tool and transform helpers
description: Partial read of a G-code gap-filling script, lines 265-304 of 696
resource: agentmemory://observation/obs_mupr3x73_73978c5da6b4
tags: ["Python", "G-code block transformation", "extruder/tool table", "filament configuration parsing", "interactive CLI prompt", "fileread"]
timestamp: 2026-10-01T16:31:07.213135+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

A partial read exposed helper functions for mapping extruder/tool metadata, defaulting temperatures, interactive tool selection, and shifting G-code blocks. These helpers are relevant to the multiboard gap-filling workflow and its handling of multiple filament settings/tools.

## Facts
- Read /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, lines 265-304 of 696 total lines (28212 bytes).
- tool_table builds per-tool rows from filament_settings_id and extruder_colour, with nozzle_diameter count controlling iteration, formatting T{tool}: name (colour).
- default_temp_for checks temperature then first_layer_temperature lists and returns the value for the given tool index, or None.
- ask_tool prints available extruders, prompts for a tool number or T-prefixed number, accepts defaults, and raises FillError on EOFError suggesting --tool N.
- transform_block docstring says it copies a donor block shifted up by dz with the E stream verbatim; the snippet notes it works for M83 and is truncated at line 304.

## Concepts
- Python
- G-code block transformation
- extruder/tool table
- filament configuration parsing
- interactive CLI prompt

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
