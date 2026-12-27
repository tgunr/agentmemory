---
type: CommandRun
title: multiboard_gapfill.py run with --tool 3 on Multiboard gcode
description: Auto-detected main extruder T4; inserted 412-line fill layer at Z=6.4
resource: agentmemory://observation/obs_muprounf_7d6f6e9596fb
tags: ["gcode gap fill", "multiboard stacked prints", "toolchange T command", "relative extrusion", "commandrun"]
timestamp: 2026-10-01T16:47:23.688608+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran multiboard_gapfill.py with --tool 3 on the Multiboard PETG gcode to test tool-number handling. The script auto-detected the main extruder as T4, cloned the Z=6.2 donor layer into a Z=6.4 fill layer using relative E, performed a T4->T3 (240C) toolchange and back, and inserted 412 lines at line 24986. Output verified with Z=6.4 extrusion plane present exactly once; exit 0.

## Facts
- Script: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Input: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Option: --tool 3; output /tmp/toolnum_test.gcode
- Main extruder auto-detected: T4
- Donor layer: Z=6.2 at line 24579 (150 extruding moves, dE=17.67, types Perimeter/External perimeter)
- Fill layer: Z=6.4 (shift +0.2), relative E verbatim
- Toolchange: T4 -> T3 (temp 240) then back to T4 via T command
- Insertion at line 24986, 412 lines added
- Verification: plane Z=6.4 present exactly once with extrusion: True
- Assembled 48722 lines total, 63 layers (was 62)
- Exit code 0

## Concepts
- gcode gap fill
- multiboard stacked prints
- toolchange T command
- relative extrusion

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/toolnum_test.gcode`

_Importance: 5 · Confidence: 1_
