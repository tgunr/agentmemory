---
type: CommandRun
title: Validated multiboard gap-fill Z-shift on input.gcode
description: Ran from /tmp/multiboard using multiboard_gapfill.py
resource: agentmemory://observation/obs_muplfeoe_09573df6f7c7
tags: ["G-code post-processing", "layer gap filling", "Z-shift transformation", "multiboard stacked prints", "commandrun"]
timestamp: 2026-10-01T13:52:05.386574+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Python script was run to test the multiboard gap-fill logic: it parsed input.gcode into layer blocks, computed the median layer spacing (0.2 mm), and produced Z-shifted replacements for all blocks at or above z=6.6. The transformation preserved line counts exactly (23,361 lines in and out), confirming it is a line-for-line Z-coordinate adjustment suitable for stacked-print post-processing.

## Facts
- Command executed: python3 heredoc importing mg from /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Read input.gcode; scanned 62 layer planes; median inter-layer gap = 0.20000000000000018
- Shift plan: shift_planes = [6.6], applying median dz to all blocks with z >= 6.6
- 31 block replacements generated; line counts preserved exactly (23361 original lines == 23361 replacement lines)
- Replacement block line-counts match originals for first 3 keys: (25074,480), (25554,471), (26025,503)
- Exit code 0, no error output

## Concepts
- G-code post-processing
- layer gap filling
- Z-shift transformation
- multiboard stacked prints

## Files
- `/tmp/multiboard/input.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
