---
type: CommandRun
title: Verified gcode_resume.py across five scenarios including relocate and error cases
description: End-to-end CLI test of G-code resume/cut script with layer cuts, XY relocation, and arg validation
resource: agentmemory://observation/obs_mtehpmbj_e0fa8dfaafae
tags: ["G-code resume", "layer-based Z cut", "XY relocation offset", "extruder resync (G92 E)", "absolute extrusion M82", "argparse validation", "commandrun"]
timestamp: 2026-08-29T14:42:53.116739+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

Ran five manual verification scenarios against gcode_resume.py to confirm resume-at-Z cutting, XY relocation, out-of-range --start handling, and argument validation. All behaviours matched expectations: cutting removes layers below the target, the extruder is resynced with G92 to the E value at the cut point, relocation applies a consistent XY offset to every subsequent move, an over-high --start clamps to the top layer and writes an empty body, and --x/--y must be paired. This confirms the resume/relocate feature works for 3D-printer G-code manipulation.

## Facts
- Script tested: /Users/davec/hermes-knowledge/scripts/gcode_resume.py against /tmp/sample.gcode
- Scenario 1: --start 0.87 produced "Resume Z=0.87 (cut line 19)", Relocate=no
- Emitted header contains comment "; ===== gcode_resume: resume above Z=0.87 (machine assumed homed; no startup/probe) ====="
- Header/startup sequence emitted: M104 S210, M140 S60, M109 S210, M190 S60, "M82 ; absolute extrusion"
- Extruder resync emitted as "G92 E11.0 ; resync extruder to resumed body" in scenario 1, and G92 E5.0 in scenario 3 (matches E value at cut point)
- Scenario 2 with --x -8.00 --y -9.00 printed "Relocate=(-8.0,-9.0)" and added "; relocated so first point is at X=-8.0000 Y=-9.0000"; first move became G1 X-8.0000 Y-9.0000 E11.0 (was X20 Y30), next G1 X12.0000 Y-9.0000 E13.0 (was X40 Y30) — so relocation is a pure XY offset (-28, -39) applied to all subsequent moves
- Scenario 3: --start 0.20 cut at line 10 (first layer) with G92 E5.0
- Scenario 4: --start 5.00 above all layers warns "using top layer Z=1.27", notes "Nothing to print above Z=1.27 (startZ is the top layer?). Wrote an empty body.", resulting Resume Z=1.27 (cut line 25)
- Scenario 5: --x without --y exits with code 2 and message "--x and --y must be specified together"
- Output format line: "Wrote <path>" plus "Resume Z=<z> (cut line <n>). Layers below removed. Relocate=..."
- Output gcodes /tmp/r1.gcode .. /tmp/r4.gcode written; layer marker comments such as ";LAYER:5" preserved

## Concepts
- G-code resume
- layer-based Z cut
- XY relocation offset
- extruder resync (G92 E)
- absolute extrusion M82
- argparse validation

## Files
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`
- `/tmp/sample.gcode`
- `/tmp/r1.gcode`
- `/tmp/r2.gcode`
- `/tmp/r3.gcode`
- `/tmp/r4.gcode`

_Importance: 5 · Confidence: 1_
