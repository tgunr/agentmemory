---
type: CommandRun
title: Multiboard G-code tool changes and filament settings
description: Terminal inspection of a Multiboard G-code print file
resource: agentmemory://observation/obs_mupr3x68_811f0bd73e7f
tags: ["G-code toolchange", "filament settings", "PETG", "PLA", "Multiboard", "commandrun"]
timestamp: 2026-10-01T16:31:07.182188+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The terminal inspected a Multiboard G-code file for tool changes and per-filament settings. It found three T4 toolchange commands, all using T4 S1 L0 D0, with one annotated as pick the tool. The file defines five filament entries mixing PETG and Breakaway PLA with corresponding temperature settings.

## Facts
- Inspected G-code file: /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Toolchange commands appear at lines 2214, 2266, and 2284; all are T4 S1 L0 D0, and line 2266 includes the annotation "; pick the tool".
- The file defines five filament settings: Generic PETG @XL 0.6, Breakaway PLA @XL 0.6, Breakaway PLA @XL 0.6, Generic PETG @XL 0.6, and Generic PETG @XL 0.6.
- Corresponding filament types are PETG;PLA;PLA;PETG;PETG.
- Nozzle temperatures are 240,230,230,240,240; first-layer temperatures are 240,220,220,240,240.

## Concepts
- G-code toolchange
- filament settings
- PETG
- PLA
- Multiboard

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 3 · Confidence: 1_
