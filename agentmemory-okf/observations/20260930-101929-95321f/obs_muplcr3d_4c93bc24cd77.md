---
type: CommandRun
title: multiboard_gapfill.py self-check failed at Z=6.6
description: Ran in /tmp/multiboard to insert a gap layer between stacked 3D-printed objects
resource: agentmemory://observation/obs_muplcr3d_4c93bc24cd77
tags: ["G-code gap filling", "3D printing multi-object stacking", "LAYER_CHANGE validation", "dE extrusion consistency check", "commandrun"]
timestamp: 2026-10-01T13:50:01.510375+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Attempted to build a gap layer at Z=6.6 by duplicating the top layer of object 1 and shifting the upper object up. The script's self-check rejected the operation because the plane at Z=6.6 already contains 2 blocks with inconsistent extrusion amounts (dE 17.71 and 39.81), indicating overlapping or conflicting geometry that needs inspection before gap insertion can proceed.

## Facts
- Command: python3 multiboard_gapfill.py input.gcode --z-gap 6.6 --tool 1 --out gap66.gcode
- input.gcode contains 62 LAYER_CHANGE markers
- Original: object 1 top layer at Z=6.2, object 2 starts at Z=6.6
- Self-check failed at plane Z=6.6: 2 blocks found, dE=['17.71', '39.81']
- Exit code 1; gap66.gcode was not successfully produced
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py

## Concepts
- G-code gap filling
- 3D printing multi-object stacking
- LAYER_CHANGE validation
- dE extrusion consistency check

## Files
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/gap66.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
