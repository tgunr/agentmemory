---
type: CommandRun
title: Inspected G-code separator block at Z=6.6 in gap66.gcode
description: Ran sed/awk on /tmp/multiboard/gap66.gcode lines 25075-25112
resource: agentmemory://observation/obs_muplmana_76e9ce98c4a4
tags: ["G-code layer change", "multiboard separator layer", "3D printer tool change T1", "wipe and retraction moves", "commandrun"]
timestamp: 2026-10-01T13:57:26.754430+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Inspected the 6.6 separator block and trailing moves in gap66.gcode to verify the multiboard gap-fill layer structure. The output confirms the separator layer at Z=6.6 uses tool T1 heated to 230°C, includes layer change markers, wipe moves with retraction, and ends with a Z lift to 6.602 followed by an extruder prime of 0.8mm.

## Facts
- Separator layer Z=6.6 is a copy of top layer Z=6.2 using tool T1
- M104 T1 S230 heats separator tool; T1 S1 L0 D0 picks it; M109 T1 S230 waits for temp
- Block contains ;LAYER_CHANGE, ;Z:6.6, ;HEIGHT:0.2, ;BEFORE_LAYER_CHANGE markers
- Wipe moves run from X204.423 Y71.22 to X207.276 Y74.346 with negative E retraction values
- End of copy shows ;WIPE_END, Z6.4 F24000, Z6.602 F720, then G1 E.8 F1500
- Command exit code was 0 with no error

## Concepts
- G-code layer change
- multiboard separator layer
- 3D printer tool change T1
- wipe and retraction moves

## Files
- `/tmp/multiboard/gap66.gcode`

_Importance: 3 · Confidence: 1_
