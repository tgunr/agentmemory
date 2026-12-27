---
type: discovery
title: Multiboard G-code separator layer analysis
description: Examined layer sequence and seam behavior around gap-fill separator in /tmp/multiboard
resource: agentmemory://observation/obs_mupk21ox_e3735fb38e75
tags: ["G-code layer sequence analysis", "multiboard gap-fill separator layer", "3D printing G-code tool change T1/T0", "discovery"]
timestamp: 2026-10-01T13:13:42.413624+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran a Python script and awk on d.gcode and d2.gcode to inspect the layer/Z-height sequence and the seam at the first separator. Confirmed that layers advance 0.2mm each, and that a separator gap-fill layer is inserted at Z=6.8 between object 1 (ending at Z=6.6) and object 2 (starting at Z=7.0), using a temporary tool T1 with E-value rebase/restore.

## Facts
- d.gcode contains 95 layers (;LAYER:0 through ;LAYER:94), Z heights increment by 0.2mm per layer from Z=0.2 to Z=19.4
- Around the first separator: ;LAYER:30 Z=6.4, ;LAYER:31 Z=6.6, ;LAYER:32 Z=6.8, ;LAYER:33 Z=7.0, ;LAYER:34 Z=7.2
- d2.gcode lines 196-215 show object 1 ending at Z=6.6, then a multiboard-gap-fill separator layer at Z=6.8 using tool T1 (copy of top layer Z=6.6), followed by T0 restore
- The gap-fill separator uses G92 E0 rebase before and G92 E33 restore after, bracketed by T1/T0 tool changes

## Concepts
- G-code layer sequence analysis
- multiboard gap-fill separator layer
- 3D printing G-code tool change T1/T0

## Files
- `/tmp/multiboard/d.gcode`
- `/tmp/multiboard/d2.gcode`

_Importance: 5 · Confidence: 1_
