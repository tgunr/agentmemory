---
type: CommandRun
title: gcode T-index vs slicer extruder numbering mismatch confirmed
description: Verified 0-based gcode tool indices vs 1-based slicer filament table
resource: agentmemory://observation/obs_mupsimoz_9783647350d4
tags: ["gcode T-index", "slicer extruder numbering", "0-based vs 1-based indexing", "filament_settings_id", "commandrun"]
timestamp: 2026-10-01T17:10:33.055381+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran a grep command to confirm the numbering mismatch between gcode T-indices and slicer extruder indices. The gcode uses T4 (0-based), which corresponds to the 5th entry in the slicer's 1-based filament_settings_id table ("Generic PETG @XL 0.6"). This validates that tool-change handling must account for the index offset when mapping gcode tools to slicer extruders.

## Facts
- gcode file: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- gcode tool commands: T4 S1 L0 D0 on lines 2214, 2266, 2284
- slicer filament_settings_id table has 5 entries: "Generic PETG @XL 0.6";"Breakaway PLA @XL 0.6";"Breakaway PLA @XL 0.6";"Generic PETG @XL 0.6";"Generic PETG @XL 0.6"
- T4 (0-based gcode index) maps to the 5th slicer entry "Generic PETG @XL 0.6", confirming the 0-based vs 1-based offset

## Concepts
- gcode T-index
- slicer extruder numbering
- 0-based vs 1-based indexing
- filament_settings_id

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
