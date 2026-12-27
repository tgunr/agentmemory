---
type: CommandRun
title: Patch failed due to non-unique old_string match
description: Attempted to expand n_tools calculation in multiboard_gapfill.py
resource: agentmemory://observation/obs_mupt9xix_735ddc6a9113
tags: ["code patching", "string replacement uniqueness", "Python scripting", "commandrun"]
timestamp: 2026-10-01T17:31:46.805949+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A patch attempted to replace a single-line n_tools assignment with a multi-line fallback chain across four config keys. The operation failed because the old_string appeared twice in the file (lines 565 and 569), making the match ambiguous. The tool requires additional context to disambiguate or replace_all=True to update both occurrences.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Old string matched 2 times at lines 565 and 569
- New string expands n_tools to check nozzle_diameter, filament_settings_id, temperature, filament_type, with fallback to 1
- Patch rejected; requires more context or replace_all=True
- File was previously read with offset/limit pagination (partial view)

## Concepts
- code patching
- string replacement uniqueness
- Python scripting

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
