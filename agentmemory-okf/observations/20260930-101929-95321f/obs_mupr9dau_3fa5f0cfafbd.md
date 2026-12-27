---
type: CommandRun
title: Inspected toolchanges and filament settings in G-code file
description: Searched Multiboard PETG G-code for T commands and per-tool tables
resource: agentmemory://observation/obs_mupr9dau_3fa5f0cfafbd
tags: ["G-code toolchange", "filament_settings_id", "3D printing slicer configuration", "commandrun"]
timestamp: 2026-10-01T16:35:21.363841+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The command grepped a G-code file for toolchange commands and per-tool configuration tables. Only tool T4 is used, appearing three times across lines 2214-2284. The file defines five tool profiles mixing PETG and Breakaway PLA with temperatures ranging from 230-240°C.

## Facts
- File: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Toolchanges found at lines 2214, 2266, 2284 — all T4 S1 L0 D0
- Five filament_settings_id entries: Generic PETG @XL 0.6, Breakaway PLA @XL 0.6, Breakaway PLA @XL 0.6, Generic PETG @XL 0.6, Generic PETG @XL 0.6
- Filament types: PETG;PLA;PLA;PETG;PETG
- Temperatures: 240,230,230,240,240

## Concepts
- G-code toolchange
- filament_settings_id
- 3D printing slicer configuration

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 4 · Confidence: 1_
