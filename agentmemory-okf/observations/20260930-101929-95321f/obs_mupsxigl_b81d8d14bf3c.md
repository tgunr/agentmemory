---
type: CommandRun
title: G-code tool mapping analysis for Multiboard print file
description: Examined T-tool commands and filament settings in Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
resource: agentmemory://observation/obs_mupsxigl_b81d8d14bf3c
tags: ["G-code tool changes", "extruder mapping", "slicer vs firmware indexing", "commandrun"]
timestamp: 2026-10-01T17:22:07.410169+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A terminal command was run to inspect tool change commands in a Multiboard G-code file. It revealed that T4 commands appear three times in the file, corresponding to Extruder 5 (Generic PETG @XL 0.6) in the slicer UI's 1-based numbering. This illustrates the offset between firmware tool indices (0-based) and slicer UI extruder numbers (1-based).

## Facts
- File path: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- G-code contains T4 tool change commands at lines 2214, 2266, and 2284 (0-based firmware indexing)
- Line 2266 includes comment "; pick the tool" alongside T4 S1 L0 D0
- Slicer UI mapping (1-based): Extruder 1=T0 Generic PETG @XL 0.6, Extruder 2=T1 Breakaway PLA @XL 0.6, Extruder 3=T2 Breakaway PLA @XL 0.6, Extruder 4=T3 Generic PETG @XL 0.6, Extruder 5=T4 Generic PETG @XL 0.6
- Firmware uses 0-based tool indices while slicer UI displays 1-based extruder numbers

## Concepts
- G-code tool changes
- extruder mapping
- slicer vs firmware indexing

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
