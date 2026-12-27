---
type: FileRead
title: Read multiboard_gapfill.py parser helpers (lines 230-279)
description: Reading a 702-line Python G-code gap-fill script; section covers config parsing and tool-label helpers
resource: agentmemory://observation/obs_muprapaq_d420a7d57279
tags: ["Python script", "G-code parsing", "configuration file parsing", "multi-material tool mapping", "filament settings", "fileread"]
timestamp: 2026-10-01T16:36:23.567276+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The agent read a section of the multiboard G-code gap-fill helper script, focusing on configuration parsing and tool-label logic. These helpers are relevant for understanding how per-tool extrusion and filament metadata are resolved when generating gap-fill toolpaths.

## Facts
- File /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py has 702 lines and 28417 bytes; read returned lines 230-279 with truncation, continuation requires offset=280.
- Helper functions include parse_config, config_list, config_str_list, tool_label, and tool_table.
- parse_config extracts key-value pairs from lines beginning with '; ' containing ' = ', splitting on the first occurrence.
- config_list converts a comma-separated config value to floats and returns None on missing or invalid input; config_str_list splits on commas and strips surrounding quotes.
- tool_label maps a tool index t to 'T%d (=physical extruder %d, %s)' using t + 1 and the matching filament_settings_id name, returning '?' when out of range.
- tool_table builds per-tool rows using nozzle_diameter count, filament_settings_id names, and extruder_colour values.

## Concepts
- Python script
- G-code parsing
- configuration file parsing
- multi-material tool mapping
- filament settings

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
