---
type: CommandRun
title: Multiboard gapfill script test suite executed
description: Ran multiboard_gapfill.py with stride, auto-gap, M600, and custom toolchange modes on test G-code files
resource: agentmemory://observation/obs_muptcea0_a8fddb0ab0a4
tags: ["G-code gap filling", "3D printing toolchange macros", "multiboard_gapfill.py", "Z-axis layer gap detection", "commandrun"]
timestamp: 2026-10-01T17:33:41.829258+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Executed a battery of tests against the multiboard_gapfill.py script to validate gap-filling behavior in G-code processing. Tests covered stride-based gap detection, automatic gap detection, standard M600 toolchanges, and custom toolchange macros. All verification checks confirmed that gap planes were inserted with proper extrusion and that toolchange commands were correctly emitted.

## Facts
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Stride mode (--stride 6.6): filled gaps at Z=6.4 and Z=13 under object starts; verified planes present with extrusion; assembled 502 lines (20 added), 97 layers (was 95)
- Auto-gap mode on synth_gapped.gcode: filled below 6.6 (fill 6.8) and below 13.2 (fill 13.4); verified both planes; assembled 587 lines (22 added), 95 layers (was 93)
- M600 toolchange mode on synth_abs.gcode: verified plane Z=6.4 present exactly once with extrusion; grep found 2 M600 occurrences in output
- Custom toolchange mode: used --custom-change 'M900 T{tool};PICK T{tool}'; output contained 'M900 T1;PICK T1'; verification passed
- All verification checks passed; exit code 0; no errors

## Concepts
- G-code gap filling
- 3D printing toolchange macros
- multiboard_gapfill.py
- Z-axis layer gap detection

## Files
- `/tmp/multiboard`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/d_abs.gcode`
- `/tmp/d2_abs.gcode`
- `/tmp/m600.gcode`
- `/tmp/cust.gcode`

_Importance: 5 · Confidence: 1_
