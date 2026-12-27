---
type: CommandRun
title: Analyzed G-code toolchanges, temps, and layer idx30 block
description: Ran grep/sed on /tmp/multiboard/input.gcode to inspect tool changes, startup temperatures, and layer 30 boundaries
resource: agentmemory://observation/obs_mupijbvw_e35581c1b724
tags: ["G-code analysis", "3D printing toolchange", "layer change", "M104/M109/M140 temperature commands", "commandrun"]
timestamp: 2026-10-01T12:31:09.545115+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Investigated input.gcode to understand toolchange behavior and layer 30 structure. Found three T4 toolchange events in the startup region with associated temperature ramping to 240°C, plus bed and nozzle shutdown near the end of the file. Captured the exact G-code surrounding layer idx30 to analyze layer-change wipe, retract, and resume behavior.

## Facts
- Working directory: /tmp/multiboard, target file: input.gcode
- Toolchange lines found at 2256, 2308, 2326; all are T4 S1 L0 D0 (one annotated "; pick the tool")
- Startup temperature lines 2234-2237 set M104 T0-T3 S0; line 2242 M140 S80 bed; line 2243 M104 T4 S175; line 2258 M109 T4 S175 wait; line 2265 M104 T4 S70 idle; line 2270 M109 T4 S175 wait; line 2296 M104 T4 S240; line 2307 M109 T4 S240; line 2333 M109 S240 T4
- Shutdown at lines 48035 (M104 T4 S0) and 48037 (M140 S0)
- Layer idx30 head (lines 24660-24700): ;LAYER_CHANGE, ;Z:6.2, ;BEFORE_LAYER_CHANGE, G92 E0.0, retract/wipe sequence, ;AFTER_LAYER_CHANGE, G1 Z6.2 F720, G1 E.8 F1500, then extrusion moves with ;WIDTH comments
- Layer idx30 tail (lines 24990-25074): continued extrusion moves with E values and ;WIDTH annotations, ending around X208.807 Y75.873

## Concepts
- G-code analysis
- 3D printing toolchange
- layer change
- M104/M109/M140 temperature commands

## Files
- `/tmp/multiboard/input.gcode`

_Importance: 5 · Confidence: 1_
