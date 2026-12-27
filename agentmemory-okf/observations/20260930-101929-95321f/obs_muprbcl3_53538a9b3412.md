---
type: FileRead
title: Read multiboard_gapfill.py lines 280-304
description: Script defines temperature lookup and interactive tool selection helpers
resource: agentmemory://observation/obs_muprbcl3_53538a9b3412
tags: ["Python CLI helper functions", "G-code multi-extruder tool selection", "EOFError handling / non-interactive execution", "configuration list lookup", "fileread"]
timestamp: 2026-10-01T16:36:53.747399+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A partial read of the gap-filling script revealed helper functions for selecting per-tool temperature defaults and interactively choosing the separator extruder. These helpers matter because non-interactive/CI runs require passing the extruder explicitly via --tool N to avoid a fatal input error.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 702 total lines, 28417 bytes
- Lines 283-288 define default_temp_for(cfg, tool), checking config keys 'temperature' and 'first_layer_temperature' via config_list(cfg, key) and returning vals[tool] when tool is within bounds; otherwise None
- Lines 291-304 define ask_tool(default, label, cfg), which prints extruder rows from tool_table(cfg), prompts the user with a default hint, raises FillError('no interactive input available - pass the separator extruder with --tool N') on EOFError, and falls back to default on empty input
- Read was limited to 25 lines starting at offset 280, so content beyond line 304 is not yet captured

## Concepts
- Python CLI helper functions
- G-code multi-extruder tool selection
- EOFError handling / non-interactive execution
- configuration list lookup

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
