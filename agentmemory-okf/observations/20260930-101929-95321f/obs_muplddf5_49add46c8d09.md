---
type: CommandRun
title: Gap fill debug run with self-check downgraded to warning
description: multiboard_gapfill.py executed on input.gcode with z-gap 6.6
resource: agentmemory://observation/obs_muplddf5_49add46c8d09
tags: ["gcode gap fill", "self-check warning", "multiboard-gap-fill", "3D printing gcode post-processing", "commandrun"]
timestamp: 2026-10-01T13:50:30.445494+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A debug copy of multiboard_gapfill.py was created by downgrading the self-check failure from a raised FillError to a logged warning, then executed to insert a gap-fill separator layer at Z=6.6. The operation assembled successfully, but the self-check still warns about an extrusion mismatch (17.71 vs 39.81) between donor and fill layers. Output gap66.gcode contains 63 layers (up from 62) with the separator block inserted at line 25075.

## Facts
- Debug copy mg_debug.py created by replacing raise FillError with log.append warning in multiboard_gapfill.py
- Gap fill at plane Z=6.6: donor layer Z=6.2 (line 24660, 151 extruding moves, dE=17.71, types Perimeter/External perimeter)
- Shift up +0.2 applied to 31 layer blocks at/above Z=6.6; fill layer shift +0.4, relative E verbatim
- Tool change T4 -> T1 (temp 230) -> T4 inserted at line 25075, 420 lines
- Self-check warning: SELF-CHECK FAILED for plane Z=6.6: 2 block(s), dE=['17.71', '39.81']
- Output gap66.gcode: 72185 lines (23750 added), 63 layers (was 62); separator markers at lines 25075 and 25494

## Concepts
- gcode gap fill
- self-check warning
- multiboard-gap-fill
- 3D printing gcode post-processing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/multiboard/mg_debug.py`
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/gap66.gcode`

_Importance: 5 · Confidence: 1_
