---
type: file_edit
title: Changed gap_list key from 'below' to 'donor' in multiboard_gapfill.py
description: post_tool_call hook after patch
resource: agentmemory://observation/obs_mupk1mxc_b367a5db1afd
tags: ["gcode stacked prints gap fill", "multiboard_gapfill.py", "Z height layer selection", "file_edit"]
timestamp: 2026-10-01T13:13:23.278227+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A patch modified the z_first fallback in multiboard_gapfill.py, changing the dictionary key accessed on gap_list[0] from 'below' to 'donor'. This affects which source board layer is used as the reference Z height when no explicit from_layer is provided. The edit applied cleanly and passed linting.

## Facts
- Path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Old string: gap_list[0]['below']
- New string: gap_list[0]['donor']
- Change at line 510 in z_first calculation
- Patch succeeded, lint status ok

## Concepts
- gcode stacked prints gap fill
- multiboard_gapfill.py
- Z height layer selection

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
