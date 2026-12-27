---
type: FileRead
title: Read multiboard_gapfill.py lines 291-320 (ask_tool, transform_block)
description: Read from /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, offset 291, limit 30 of 702 lines
resource: agentmemory://observation/obs_muprg8ks_f58cebec69f9
tags: ["G-code tool extruder selection", "G-code block transformation with Z offset", "M82 absolute vs M83 relative extrusion", "G92 E re-anchoring", "Python CLI interactive input handling", "fileread"]
timestamp: 2026-10-01T16:40:41.832487+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The agent read the middle section of a G-code gap-fill helper script to understand its user-prompting and block-transformation logic. These functions determine the separator extruder choice and vertically shift donor blocks while preserving extrusion data, which matters for correctly generating stacked multi-board prints.

## Facts
- File is 702 lines long, 28417 bytes, at /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py; read shows lines 291-320 with more content remaining (offset 321 to continue).
- Function ask_tool(default, label, cfg) prints all extruders from tool_table(cfg), then prompts interactively for a tool number with hint '[default]'; accepts 'T4'/'4' via regex [Tt]?\d+ and lstrip('Tt'), returns default on empty input; EOFError is converted to FillError('no interactive input available - pass the separator extruder with --tool N').
- Function transform_block(block_lines, dz) copies a donor block shifted up by dz and keeps the E stream verbatim; it skips M73 lines, rewrites Z comments via Z_COMMENT regex adding dz, and docstring notes it handles M83 relative deltas directly and M82 absolute streams when preceded by a G92 re-anchor to the donor block's starting E (in-block G92s preserved).

## Concepts
- G-code tool extruder selection
- G-code block transformation with Z offset
- M82 absolute vs M83 relative extrusion
- G92 E re-anchoring
- Python CLI interactive input handling

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
