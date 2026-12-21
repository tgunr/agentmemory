---
type: file_edit
title: Fix Z-parameter capture indentation in G-code move parser
description: Z height now read from any move line, not only extruding moves
resource: agentmemory://observation/obs_mupjnhr7_a3a29059362b
tags: ["G-code parsing", "Python indentation bug fix", "stacked prints", "Z height tracking", "file_edit"]
timestamp: 2026-10-01T13:02:23.390657+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Fixed an indentation bug in the multi-board gap-fill script where the Z parameter was only parsed when the move also had positive extrusion. Now Z is read from any MOVE_RE-matching line, so travel moves also establish the block's Z height — important for correctly placing or gap-filling G-code blocks. The patch reported success with no lint errors.

## Facts
- Edited /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py via patch hook
- Dedented the ZPARAM_RE block so it sits at the same level as the E-parameter check instead of inside "if e > 0:"
- Z height (cur['z']) is now captured even on travel moves with no extrusion (E <= 0)
- cur['z'] is only set if it is still None (first move's Z wins)
- Extrusion accumulation (cur['de'], cur['moves']) for e > 0 is unchanged
- Patch applied successfully; lint status ok

## Concepts
- G-code parsing
- Python indentation bug fix
- stacked prints
- Z height tracking

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
