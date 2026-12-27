---
type: CommandRun
title: Inspected G-code tool commands and slicer filament table
description: Only T4 appears in tool commands; slicer defines five extruders
resource: agentmemory://observation/obs_mups2upe_d1fdbe8e93e2
tags: ["G-code toolchange", "PrusaSlicer filament settings", "extruder mapping", "commandrun"]
timestamp: 2026-10-01T16:58:16.943092+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The inspected G-code only invokes T4, corresponding to slicer extruder 5 (Generic PETG), even though the slicer configuration defines five extruders including breakaway PLA. This indicates the generated print path uses only one extruder despite the multi-extruder setup.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- G-code tool commands found: T4 S1 L0 D0 at lines 2214, 2266, and 2284
- Slicer extruder 1 maps to T0: Generic PETG @XL 0.6
- Slicer extruder 2 maps to T1: Breakaway PLA @XL 0.6
- Slicer extruder 3 maps to T2: Breakaway PLA @XL 0.6
- Slicer extruder 4 maps to T3: Generic PETG @XL 0.6
- Slicer extruder 5 maps to T4: Generic PETG @XL 0.6
- Slicer filament types: PETG;PLA;PLA;PETG;PETG

## Concepts
- G-code toolchange
- PrusaSlicer filament settings
- extruder mapping

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
