---
type: FileRead
title: Read multiboard_gapfill.py gap-filling logic
description: Lines 506-560 of 702 in /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupshllp_5eeff2345a6d
tags: ["G-code gap filling", "multiboard stacked prints", "Z-shift planning", "extruder tool selection", "fileread"]
timestamp: 2026-10-01T17:09:44.985197+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The agent read a section of multiboard_gapfill.py implementing G-code gap filling for stacked 3D prints. The code auto-detects the main extruder, selects a separator extruder, plans cumulative Z-shifts across layer blocks, and builds per-gap insertion planes with adjusted Z values. This matters because it defines how separator extruders and Z-offsets are inserted between stacked print layers.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py, 702 total lines, 28428 bytes
- Read truncated content lines 506-560; continuation at offset 561
- Main extruder is auto-detected from the donor layer block at z_first; raises FillError if no matching layer block
- Separator extruder is user-selected via --tool flag or interactive prompt; required in non-interactive mode
- Z-shift plan shifts whole layer blocks upward at sep_in planes using cumulative stride shifts (dz)
- Per-gap insertions compute z_fill as sep_in plus cumulative shift from boundaries strictly below, rounded to 3 decimals

## Concepts
- G-code gap filling
- multiboard stacked prints
- Z-shift planning
- extruder tool selection

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
