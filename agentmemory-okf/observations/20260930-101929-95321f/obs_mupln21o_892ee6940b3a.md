---
type: CommandRun
title: Invariant check failed (E discontinuity) but wrapper rebuild and package tests passed
description: Stream continuity check on d2.gcode copy-end vs next-original E values
resource: agentmemory://observation/obs_mupln21o_892ee6940b3a
tags: ["E-axis continuity", "gap-fill re-anchor", "G-code extrusion continuity", "Cura post-processing wrapper", "commandrun"]
timestamp: 2026-10-01T13:58:02.266392+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The stream-continuity invariant check revealed that copied gap-fill blocks end at E values (33.0, 65.0) that do not match the immediately following original E values (33.5, 65.5), indicating an E-continuity bug in the gap-fill copy logic. Despite this, the Cura wrapper was successfully rebuilt from the fixed engine (720 lines, syntax valid) and the package layout/execute test passed.

## Facts
- Copy-end E=33.0 but next original E=33.5; continuity False
- Copy-end E=65.0 but next original E=65.5; continuity False
- Cura wrapper MultiboardGapFill.py rebuilt: 720 lines, AST syntax OK
- Package test passed: schema parses as JSON, settings list includes custom_change, fan, sep_tool, stride, temp, toolchange, z_gap
- Package-layout execute == verified build: True

## Concepts
- E-axis continuity
- gap-fill re-anchor
- G-code extrusion continuity
- Cura post-processing wrapper

## Files
- `d2.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`

_Importance: 6 · Confidence: 1_
