---
type: CommandRun
title: G-code layer duplication found in dbg.gcode
description: Debugging multiboard gap-fill insertion in /tmp/multiboard/dbg.gcode
resource: agentmemory://observation/obs_muplfof9_54b93fb09153
tags: ["G-code", "multiboard gap-fill", "layer duplication", "3D printing slicer debug", "commandrun"]
timestamp: 2026-10-01T13:52:18.019059+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Inspected dbg.gcode to locate where layer duplication begins after the multiboard gap-fill separator insertion. The separator layer (Z=6.6, tool T1) is correctly inserted between layers 31 and 32, but immediately after the gap-fill end marker, the layer 32 block (Z=6.8) appears twice with identical coordinates and extrusion values, indicating a bug where the main layer block is emitted both before and after the separator logic.

## Facts
- Separator layer block at lines 166-176: Z=6.6 copy of top layer Z=6.4, tool T1
- Layer 30 block (Z=6.2) and layer 31 block (Z=6.4) appear before the separator insertion
- Gap-fill uses T1 tool, G92 E0 rebase, then G92 E66 restore and T0 switch back to main tool
- Layer 32 block (Z=6.8, X10 Y10 to X20 Y20, E67/E68) is duplicated immediately after the gap-fill end marker
- Duplication starts after "; ===== multiboard-gap-fill end =====" where layer 32 content repeats identically

## Concepts
- G-code
- multiboard gap-fill
- layer duplication
- 3D printing slicer debug

## Files
- `/tmp/multiboard/dbg.gcode`

_Importance: 5 · Confidence: 1_
