---
type: FileRead
title: Read multiboard_gapfill.py lines 580-604
description: Reading Python G-code gap fill script in gcode-stacked-prints skill
resource: agentmemory://observation/obs_mupt2h9l_cfb132042f87
tags: ["G-code post-processing", "donor layer selection", "extruder tool validation", "gap fill script", "fileread"]
timestamp: 2026-10-01T17:25:59.141746+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read a section of multiboard_gapfill.py that implements donor layer selection and validation for G-code gap filling between stacked prints. The code locates the source block at the donor Z height, validates it has extrusion, identifies the main tool (defaulting to T0), ensures the separator tool differs from the main tool, and checks the motion mode. This is core logic for multi-material/extruder G-code post-processing.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- File is 730 lines total, 30139 bytes, not truncated content shown
- Read offset 580 limit 25 showed lines 580-604; hint suggests offset=605 to continue
- Code finds source blocks at donor Z layer using abs(b['z'] - z_src) < 1e-3
- Raises FillError if no layer block at donor Z, or if ambiguous donor Z (multiple blocks share it)
- Validates donor layer has extrusion (src['de'] > 0.5)
- Determines main tool at insert point; defaults to T0 if no T command found
- Raises FillError if separator extruder equals main extruder at donor Z
- Checks if G-code mode before insert_at is relative via mode_before()

## Concepts
- G-code post-processing
- donor layer selection
- extruder tool validation
- gap fill script

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
