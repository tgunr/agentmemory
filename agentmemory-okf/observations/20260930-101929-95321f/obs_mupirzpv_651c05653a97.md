---
type: Error
title: skill_manage create failed: missing file_path for gcode-stacked-prints
description: Attempted to register insert_gap_layer.py documentation without file_path
resource: agentmemory://observation/obs_mupirzpv_651c05653a97
tags: ["gcode gap filler", "PrusaSlicer stacked prints", "sacrificial separator layer", "multiboard gcode editing", "3D printing gcode post-processing", "error"]
timestamp: 2026-10-01T12:37:53.678633+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A skill_manage create operation attempted to document the gcode-stacked-prints skill, which covers scripts/insert_gap_layer.py — a tool that inserts sacrificial separator layers between stacked 3D print objects to prevent fusing at the air gap. The operation failed because write_file requires a file_path parameter, which was not provided. The skill covers gap detection, toolchanged separator insertion, Prusa XL multi-tool specifics, and validation workflow.

## Facts
- Tool: skill_manage, action: create, skill name: gcode-stacked-prints
- Error: file_path is required for write_file operation (example: references/api-guide.md)
- Skill describes scripts/insert_gap_layer.py which fills vertical air gaps in PrusaSlicer gcode with a sacrificial separator layer
- Script detects gaps where Z jump > 1.5x median plane spacing in ;Z: sequence
- Separator copies lower object's top layer, shifts it into gap, wraps in toolchanges for different extruder
- Output written to INPUT_gapfill.gcode, never overwrites input (non-destructive)
- Designed for Prusa XL multi-tool files (PrusaSlicer 2.9.x) with relative extrusion M83

## Concepts
- gcode gap filler
- PrusaSlicer stacked prints
- sacrificial separator layer
- multiboard gcode editing
- 3D printing gcode post-processing

## Files
- `scripts/insert_gap_layer.py`

_Importance: 4 · Confidence: 1_
