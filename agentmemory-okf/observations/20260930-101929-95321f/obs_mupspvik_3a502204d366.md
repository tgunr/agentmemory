---
type: discovery
title: G-code tool mapping inspected for Multiboard PETG print
description: Examined toolchange commands and slicer filament table in a PETG/XL 0.6mm G-code file
resource: agentmemory://observation/obs_mupspvik_3a502204d366
tags: ["G-code", "tool change command", "slicer filament settings", "3D printing", "impresión 3D", "discovery"]
timestamp: 2026-10-01T17:16:11.081154+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A terminal command searched the G-code for toolchange commands and printed the slicer's extruder-to-tool mapping. The print uses tool T4 exclusively at lines 2214-2284, which corresponds to Extruder 5 loaded with Generic PETG @XL 0.6. This confirms the active material/tool relationship for the Multiboard print job.

## Facts
- File inspected: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Toolchange commands (0-based T-index) found at lines 2214, 2266, 2284, all using T4 S1 L0 D0
- Slicer table maps 5 extruders 1-based to T0-T4: Extruder 1=T0 Generic PETG @XL 0.6, Extruder 2=T1 Breakaway PLA @XL 0.6, Extruder 3=T2 Breakaway PLA @XL 0.6, Extruder 4=T3 Generic PETG @XL 0.6, Extruder 5=T4 Generic PETG @XL 0.6
- Command exit code 0, no errors

## Concepts
- G-code
- tool change command
- slicer filament settings
- 3D printing
- impresión 3D

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
