---
type: CommandRun
title: Diagnose layer Z values and E stream around insert boundary in gap66.gcode
description: Script bug: Z stored in index 1 but read from index 0; only total layers printed
resource: agentmemory://observation/obs_muplmh4j_a89afc44da0c
tags: ["G-code layer parsing", "E-axis extrusion stream", "multiboard print inspection", "commandrun"]
timestamp: 2026-10-01T13:57:35.151735+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Diagnostic command inspected gap66.gcode: layer count is 63, but the Z-filter print failed due to an index bug (Z parsed into seq[-1][1] yet read as seq[i][0]). Boundary E-stream inspection shows donor-end small extrusions transitioning to insert-block larger primed extrusions at the T1 block start.

## Facts
- gap66.gcode has 63 total layers
- Python layer-Z diagnostic read the wrong tuple element (seq[i][0] instead of seq[i][1]), so no matching layers were printed
- E stream at insert boundary (lines 25470-25478) shows donor end extrusions around X204/Y71 with small E increments (0.00544-0.00608)
- Insert block first extrusions after prime (lines 25120-25135) start at X180.435 Y71.432 E.65954 with larger increments (~0.658-0.659)

## Concepts
- G-code layer parsing
- E-axis extrusion stream
- multiboard print inspection

## Files
- `/tmp/multiboard/gap66.gcode`

_Importance: 4 · Confidence: 1_
