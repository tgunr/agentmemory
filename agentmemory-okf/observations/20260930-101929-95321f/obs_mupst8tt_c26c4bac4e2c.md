---
type: FileRead
title: Read multiboard_gapfill.py lines 263-277
description: Python file in gcode-stacked-prints scripts
resource: agentmemory://observation/obs_mupst8tt_c26c4bac4e2c
tags: ["Python", "G-code", "filament settings", "extruder configuration", "fileread"]
timestamp: 2026-10-01T17:18:48.302886+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Read a section of multiboard_gapfill.py showing tool labeling and table generation functions. These functions extract filament names and extruder configuration from a config object to generate G-code tool definitions. The file is part of a stacked prints G-code processing skillset.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- File is 702 lines total, 28428 bytes; read was truncated at line 277
- Function tool_label(cfg, t) returns formatted string 'T%d (Extruder %d, %s)' using filament_settings_id from config
- Function tool_table(cfg) builds rows from filament names, extruder colours, and nozzle diameters
- Both functions use config_str_list and config_list helpers to read configuration values
- Read offset was 263 with limit 15; hint suggests offset=278 to continue

## Concepts
- Python
- G-code
- filament settings
- extruder configuration

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
