---
type: CommandRun
title: Analyzed G-code layer Z markers and lift behavior
description: Parsed Paint Cones_0.6n_0.2mm_PETG,PLA gcode to inspect ;Z: markers and actual Z positions
resource: agentmemory://observation/obs_mtehs2wv_620ceef348d5
tags: ["G-code layer change parsing", "3D printing Z-hop and lift moves", "PrusaSlicer layer height markers", "commandrun"]
timestamp: 2026-08-29T14:44:47.930287+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

A Python script parsed a PrusaSlicer-style G-code file to examine layer-change structure. It found that actual G1 Z commands within a layer can exceed the nominal layer ;Z: value (e.g., Z.556 and Z.644 at ;Z:0.2), indicating Z-hop or travel lifts. The marker sequence skips Z=0.87 entirely, jumping from 0.8 to 0.98.

## Facts
- File path: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode
- First LAYER_CHANGE block at line 3567 shows ;Z:0.2 but subsequent G1 moves include Z2.6, Z.2, Z.556, Z.644 within the same layer
- Total 288 ;Z: markers; min Z = 0.2, max Z = 41.6
- First 10 ;Z: values: 0.2, 0.4, 0.58, 0.6, 0.8, 0.98, 1.0, 1.2, 1.38, 1.4 — Z=0.87 does not exist as a marker
- First ;Z: >= 0.87 is at line 28686 with Z=0.98, preceded by ;LAYER_CHANGE at 28685 and ;HEIGHT:0.18

## Concepts
- G-code layer change parsing
- 3D printing Z-hop and lift moves
- PrusaSlicer layer height markers

## Files
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`

_Importance: 5 · Confidence: 1_
