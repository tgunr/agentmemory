---
type: file_edit
title: Cumulative stride shift applied to gap fill z-coordinate
description: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupk182s_90cc2c316b36
tags: ["gap fill", "cumulative stride shifts", "gcode-stacked-prints", "modo de llenado de huecos", "file_edit"]
timestamp: 2026-10-01T13:13:04.033560+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Patched multiboard_gapfill.py so each gap's fill height accounts for cumulative stride shifts below the separator input plane, and the separator output plane is recorded. The donor block is now used as the default z source instead of g['below']. This affects how gaps between stacked prints are filled in G-code generation.

## Facts
- Replaced z_fill = g['missing'][0] with cumulative shift logic: n_below = count of shift_planes strictly below sep_in, z_fill = round(sep_in + n_below * med, 3)
- Added g['sep_out'] = z_fill assignment
- Changed fallback z_src from g['below'] to g['donor'] when opts.from_layer is None
- Patch succeeded, lint status ok, file modified at the resolved path

## Concepts
- gap fill
- cumulative stride shifts
- gcode-stacked-prints
- modo de llenado de huecos

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
