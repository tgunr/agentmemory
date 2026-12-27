---
type: CommandRun
title: Confirmed gcode T-index vs slicer extruder numbering mismatch
description: Terminal grep on Multiboard PETG gcode file
resource: agentmemory://observation/obs_mupsqwb7_b610c1728128
tags: ["gcode T-index", "slicer extruder numbering", "0-based vs 1-based indexing", "filament_settings_id", "commandrun"]
timestamp: 2026-10-01T17:16:58.768363+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran grep to confirm numbering mismatch between gcode T-commands and slicer extruder indices. The gcode contains T4 tool changes on lines 2214, 2266, and 2284, while the slicer header lists 5 filament settings in 1-based order. T4 in 0-based gcode indexing corresponds to the 5th filament setting (Generic PETG @XL 0.6), confirming the 0-based vs 1-based offset.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- gcode uses T4 tool commands at lines 2214, 2266, and 2284
- slicer filament_settings_id lists 5 entries in order: Generic PETG @XL 0.6, Breakaway PLA @XL 0.6, Breakaway PLA @XL 0.6, Generic PETG @XL 0.6, Generic PETG @XL 0.6
- T4 in 0-based gcode indexing corresponds to the 5th slicer entry (1-based): Generic PETG @XL 0.6

## Concepts
- gcode T-index
- slicer extruder numbering
- 0-based vs 1-based indexing
- filament_settings_id

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
