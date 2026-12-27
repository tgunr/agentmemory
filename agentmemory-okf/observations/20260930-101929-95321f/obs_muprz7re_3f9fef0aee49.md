---
type: FileRead
title: Read multiboard_gapfill.py tool and temperature helpers
description: Lines 271-300 of 702 in the G-code stacked print gap-fill script.
resource: agentmemory://observation/obs_muprz7re_3f9fef0aee49
tags: ["Python CLI helper", "G-code generation", "multi-extruder tool selection", "printer configuration parsing", "temperature defaults", "fileread"]
timestamp: 2026-10-01T16:55:27.238274+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

A read of the multiboard gap-fill script exposed helper functions for listing multi-tool extruders and choosing default temperatures. These helpers map printer configuration settings to numbered tool rows and support interactive selection in the gap-fill workflow. The read stopped at line 300, leaving the remaining 402 lines unread.

## Facts
- Read /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py at offset 271 with limit 30; output covered lines 271-300 of 702 total lines and was truncated (file size 28438 bytes).
- tool_table(cfg) builds extruder rows from filament_settings_id names and extruder_colour values, using nozzle_diameter length as the base tool count and looping to max(n, len(names), 1).
- Missing names are rendered as '?' and missing colours as empty; each row uses the format '  Extruder %d (T%d): %s%s' with the colour appended in parentheses when present.
- default_temp_for(cfg, tool) checks config_list(cfg, 'temperature') first, then 'first_layer_temperature', and returns vals[tool] when tool is less than the list length, otherwise None.
- ask_tool(default, label, cfg) prints the available extruder rows, prompts with a default hint, and raises FillError('no interactive input available - pass the ...') on EOFError; the prompt message is truncated in this read.

## Concepts
- Python CLI helper
- G-code generation
- multi-extruder tool selection
- printer configuration parsing
- temperature defaults

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
