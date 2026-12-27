---
type: CommandRun
title: G-code tool change and extruder mapping inspection
description: Multiboard PETG G-code file at /Volumes/projects/3D/Multiboard/
resource: agentmemory://observation/obs_mupsnlvv_30d1525b765e
tags: ["G-code tool changes", "slicer extruder mapping", "filament settings", "3D printing G-code", "commandrun"]
timestamp: 2026-10-01T17:14:25.289072+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Inspected a Multiboard G-code file to correlate tool change commands with slicer extruder assignments. Found T4 tool changes at lines 2214, 2266, and 2284, corresponding to Extruder 5 (Generic PETG @XL 0.6) in the slicer UI's 1-based indexing. This confirms T4 is used for PETG printing in this file.

## Facts
- File path: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Tool commands (0-based T-index) found at lines 2214, 2266, 2284, all using T4
- Slicer UI (1-based extruders) maps 5 extruders: Extruder 1=T0 Generic PETG @XL 0.6, Extruder 2=T1 Breakaway PLA @XL 0.6, Extruder 3=T2 Breakaway PLA @XL 0.6, Extruder 4=T3 Generic PETG @XL 0.6, Extruder 5=T4 Generic PETG @XL 0.6

## Concepts
- G-code tool changes
- slicer extruder mapping
- filament settings
- 3D printing G-code

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
