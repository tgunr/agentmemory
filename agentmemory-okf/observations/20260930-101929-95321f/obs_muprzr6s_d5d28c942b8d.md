---
type: CommandRun
title: Mapped G-code T indices to slicer extruders
description: Post-tool inspection of Multiboard PETG G-code
resource: agentmemory://observation/obs_muprzr6s_d5d28c942b8d
tags: ["G-code tool indexing", "0-based vs 1-based extruder mapping", "multi-material printing", "PETG", "breakaway PLA", "slicer filament settings", "Multiboard", "commandrun"]
timestamp: 2026-10-01T16:55:52.417883+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Inspected the Multiboard G-code to resolve the tool/extruder index mismatch. The G-code uses 0-based T values while the slicer table is 1-based, with T4 corresponding to extruder 5. This mapping is needed to correctly interpret tool changes and material assignments.

## Facts
- The G-code file uses 0-based tool indices, so T4 is the 5th tool.
- G-code contains T4 S1 L0 D0 tool change lines at lines 2214, 2266, and 2284; line 2266 includes the comment '; pick the tool'.
- The slicer filament_settings_id table is 1-based for extruders 1-5 and maps Extruder 1 = T0 Generic PETG @XL 0.6, Extruder 2 = T1 Breakaway PLA @XL 0.6, Extruder 3 = T2 Breakaway PLA @XL 0.6, Extruder 4 = T3 Generic PETG @XL 0.6, and Extruder 5 = T4 Generic PETG @XL 0.6.
- The terminal command exited with code 0 and no error.

## Concepts
- G-code tool indexing
- 0-based vs 1-based extruder mapping
- multi-material printing
- PETG
- breakaway PLA
- slicer filament settings
- Multiboard

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
