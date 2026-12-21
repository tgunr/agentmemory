---
type: CommandRun
title: G-code layer structure analysis via Python script
description: Inspected Paint Cones .gcode file for layer change markers and Z-move patterns
resource: agentmemory://observation/obs_mtehrscv_7654a8207bff
tags: ["G-code layer change markers", ";LAYER_CHANGE", ";Z: layer height comments", "3D printing slicer output structure", "commandrun"]
timestamp: 2026-08-29T14:44:34.249031+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

A Python script parsed the G-code file to identify layer change conventions. It found 288 ;LAYER_CHANGE and ;Z: comments, with the first real layer Z move at line 3571 (G1 Z2.6). The file uses ;LAYER_CHANGE, ;BEFORE_LAYER_CHANGE, and ;AFTER_LAYER_CHANGE comments to bracket layer transitions, plus ;Z: comments marking layer heights.

## Facts
- File analyzed: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode
- Top comment tokens: WIDTH (149244), WIPE_START/WIPE_END (11558 each), TYPE (10687), HEIGHT (485), LAYER_CHANGE (288), Z (288), BEFORE_LAYER_CHANGE (287), AFTER_LAYER_CHANGE (287)
- LAYER references appear at line indices 3386, 3394, 3556, 3567 (;LAYER_CHANGE), 6360, 8379 (;LAYER_CHANGE), 8382 (;BEFORE_LAYER_CHANGE), 8404 (;AFTER_LAYER_CHANGE)
- First Z moves: idx 3473 G0 Z5, 3571 G1 Z2.6 F720 (first actual layer Z), then repeated G1 Z.2 F720 moves
- 288 occurrences of ;Z: comments found, first at indices 3568, 8380, 14648, 15552, 22186

## Concepts
- G-code layer change markers
- ;LAYER_CHANGE
- ;Z: layer height comments
- 3D printing slicer output structure

## Files
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`

_Importance: 5 · Confidence: 1_
