---
type: FileRead
title: Read gap fill insertion logic in multiboard_gapfill.py
description: Lines 560-609 of G-code stacked prints gap fill script
resource: agentmemory://observation/obs_mupllpx9_2115f9e5142f
tags: ["G-code gap fill", "tool change logic", "extrusion E-mode rebasing", "multiboard stacked prints", "fileread"]
timestamp: 2026-10-01T13:56:59.897340+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read the middle section of multiboard_gapfill.py showing how gap fill layers are inserted between donor layers. The code validates extrusion presence, selects main/separator tools with safety checks, manages temperature and E-mode state, builds insertion blocks via build_insert(), logs diagnostic info, and assembles the final G-code output by merging insertions with the original line stream.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 693 total lines, 28025 bytes
- Read offset 560, limit 50, showing lines 560-609; truncated, continues at offset 610
- Code validates donor layer has extrusion, raises FillError if none found
- Determines main extruder tool via active_tool(), defaults to T0 if no T command found
- Raises FillError if separator extruder equals main extruder at the fill Z
- Handles relative vs absolute E mode, rebases E with G92 wrapping for absolute mode
- Calls build_insert() to generate tool change, temperature, fan, and extrusion insertions
- Logs donor layer Z, line number, move count, dE, and move types
- Assembles output by interleaving insertions and line_map replacements into original lines

## Concepts
- G-code gap fill
- tool change logic
- extrusion E-mode rebasing
- multiboard stacked prints

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
