---
type: CommandRun
title: Dry-run gap-layer insertion script on input.gcode
description: Ran insert_gap_layer.py in /tmp/multiboard with --dry-run
resource: agentmemory://observation/obs_mupio8an_bd62b8420104
tags: ["G-code post-processing", "gap filling", "tool change", "3D printing", "dry run", "commandrun"]
timestamp: 2026-10-01T12:34:58.171879+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A gap-layer insertion post-processing script was run in dry-run mode on input.gcode inside /tmp/multiboard. It identified a vertical gap from Z=6.2 to Z=6.6 and planned to insert a fill layer at Z=6.4 with a temporary tool change from T4 to T1 at 230°C separator temperature, then revert to T4, but no file modifications were made.

## Facts
- Gap detected between Z planes 6.2 and 6.6, median height 0.2mm
- Donor layer at Z=6.2 (line 24660), 151 extruding moves, dE=17.71, types Perimeter/External perimeter
- Fill layer planned at Z=6.4 (shift +0.2)
- Tool change T4 -> T1 at separator temp 230, then back to T4
- Insert position: line 25075, 420 lines
- Dry run executed, nothing written (exit code 0)

## Concepts
- G-code post-processing
- gap filling
- tool change
- 3D printing
- dry run

## Files
- `/tmp/multiboard/input.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`

_Importance: 5 · Confidence: 1_
