---
type: file_edit
title: Replace replacements dict with line_map in multiboard_gapfill.py
description: Output assembly loop changed from one-to-many to single optional line replacement
resource: agentmemory://observation/obs_muplg9mw_adca7b93e760
tags: ["Python code editing", "G-code post-processing", "line replacement logic", "file_edit"]
timestamp: 2026-10-01T13:52:45.509971+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The patch changes the output assembly logic in multiboard_gapfill.py to use a `line_map` dictionary instead of `replacements`. Previously each source line could map to multiple replacement lines; now it maps to at most one optional replacement line, simplifying replacement semantics from one-to-many to one-to-one-or-none.

## Facts
- File modified: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Replaced `replacements[i]` list iteration with `line_map[i]` single-line lookup in output assembly
- `line_map[i]` can be None; only non-None values are appended with newline normalization
- Patch applied successfully; lint status ok

## Concepts
- Python code editing
- G-code post-processing
- line replacement logic

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
