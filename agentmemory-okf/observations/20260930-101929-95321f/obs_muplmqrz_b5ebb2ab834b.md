---
type: discovery
title: Bug: absolute-E re-anchor off by +1 in multiboard_gapfill.py
description: D2 gapped synthetic test shows E re-anchor mismatch
resource: agentmemory://observation/obs_muplmqrz_b5ebb2ab834b
tags: ["absolute E re-anchor bug", "multiboard gapfill", "G92 E continuity", "gcode post-processing", "discovery"]
timestamp: 2026-10-01T13:57:47.661119+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 7
confidence: 1
---
# Summary

Testing multiboard_gapfill.py revealed that in absolute-E mode (D2 gapped case), the G92 E re-anchor value is 1.0 less than the last E value before the insert (32 vs 33, 64 vs 65). This off-by-one (or off-by-prime) discrepancy breaks absolute-E continuity across gap-fill inserts and must be fixed so the re-anchor matches the preceding E value exactly.

## Facts
- Script: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Test D2 (gapped synthetic, stride 6.6): 2 gaps filled at Z=6.8 and Z=13.4, 586 lines (22 added), 95 layers (was 93)
- Absolute-E re-anchor at line 206: G92 E32; at line 409: G92 E64
- Last E before insert: 33.0 and 65.0 respectively — re-anchor is 1.0 lower than expected
- Match check returned False for both inserts
- Test D (gapless synthetic, stride 6.6): 2 separators, shifted material up, 501 lines (20 added), 97 layers (was 95)
- E-flow inside 6.6 insert uses relative E mode: prime 0.8 then beads

## Concepts
- absolute E re-anchor bug
- multiboard gapfill
- G92 E continuity
- gcode post-processing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `d2.gcode`

_Importance: 7 · Confidence: 1_
