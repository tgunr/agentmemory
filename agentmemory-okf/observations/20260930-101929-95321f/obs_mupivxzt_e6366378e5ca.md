---
type: CommandRun
title: Run G-code gap layer insertion script
description: Testing gcode-stacked-prints script on Multiboard G-code
resource: agentmemory://observation/obs_mupivxzt_e6366378e5ca
tags: ["G-code manipulation", "layer insertion", "toolchange management", "gap fill", "commandrun"]
timestamp: 2026-10-01T12:40:58.070174+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The insert_gap_layer.py script was executed to add a gap layer to a Multiboard G-code file. The resulting file was verified against a known working build in /tmp/multiboard, and the outputs were identical, confirming the script's correctness for this use case.

## Facts
- Script used: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py
- Target file: Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode
- Inserted gap layer at Z=6.4 (shift of +0.2 from donor Z=6.2)
- Toolchange sequence: T4 -> T1 (separator temp 230) -> T4
- Added 420 lines and 1 layer (total 63 layers)
- Output file matches the tested /tmp/multiboard build exactly via cmp

## Concepts
- G-code manipulation
- layer insertion
- toolchange management
- gap fill

## Files
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m_gapfill.gcode`

_Importance: 6 · Confidence: 1_
