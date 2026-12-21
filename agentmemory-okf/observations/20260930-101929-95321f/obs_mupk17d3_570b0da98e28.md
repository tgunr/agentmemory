---
type: file_edit
title: Clarified --stride help text in multiboard_gapfill.py
description: Updated CLI help for stride semantics in G-code stacked print gap-fill script
resource: agentmemory://observation/obs_mupk17d3_570b0da98e28
tags: ["G-code stacked printing", "CLI argument help", "multiboard gap fill", "stride parameter", "file_edit"]
timestamp: 2026-10-01T13:13:03.109196+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A CLI help-text edit clarified how --stride is interpreted for stacked G-code prints: it marks the Z position where object 2 starts and separators are placed under each object start. This is documentation-only and should not change script behavior.

## Facts
- Patched /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Replaced help text for --stride from 'object height/pitch; separators at k*stride-lh' to 'object pitch: Z where object 2 starts; separators under each object start'
- Patch reported success with lint status ok and empty output

## Concepts
- G-code stacked printing
- CLI argument help
- multiboard gap fill
- stride parameter

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
