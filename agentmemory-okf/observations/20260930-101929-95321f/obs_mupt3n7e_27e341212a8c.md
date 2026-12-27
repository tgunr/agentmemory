---
type: CommandRun
title: Debugged filament_settings_id config parsing bug
description: Ran inline Python against multiboard_gapfill.py to inspect config value handling
resource: agentmemory://observation/obs_mupt3n7e_27e341212a8c
tags: ["G-code config parsing", "filament_settings_id", "tool_label lookup", "config_str_list semicolon splitting bug", "commandrun"]
timestamp: 2026-10-01T17:26:53.493843+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

An inline Python debug script loaded multiboard_gapfill.py and parsed /tmp/toolnum_check.gcode to investigate how filament_settings_id is handled. The value is stored as a semicolon-separated string of quoted filament names, but config_str_list does not split on semicolons, returning one concatenated string. Additionally, tool_label for tool index 3 resolves to "T3 (Extruder 4, ?)" with an unresolved label, indicating a gap in label lookup.

## Facts
- Module loaded from /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Config read from /tmp/toolnum_check.gcode via mg.parse_config(lines)
- Key 'filament_settings_id' is present in parsed config
- Raw value repr: '"Generic PETG @XL 0.6";"Breakaway PLA @XL 0.6";"Breakaway PLA @XL 0.6";"Generic PETG @XL 0.6";"Generic PETG @XL 0.6"'
- mg.config_str_list returns a single list element containing all semicolon-joined quoted names instead of splitting them
- mg.tool_label(cfg, 3) returns "T3 (Extruder 4, ?)" with unresolved label (?)
- Exit code 0, no error

## Concepts
- G-code config parsing
- filament_settings_id
- tool_label lookup
- config_str_list semicolon splitting bug

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/toolnum_check.gcode`

_Importance: 5 · Confidence: 1_
