---
type: CommandRun
title: Tested insert_gap_layer.py script across interactive and validation scenarios
description: Ran in /tmp/multiboard testing gap layer insertion in G-code
resource: agentmemory://observation/obs_mupipjqi_733a6e78a9b9
tags: ["G-code gap layer insertion", "3D printing tool change", "CLI input validation", "stdin interactive prompts", "commandrun"]
timestamp: 2026-10-01T12:35:59.652829+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

Executed a comprehensive test suite for insert_gap_layer.py covering interactive stdin input, explicit --z-gap, and three validation rejection cases (same tool, tool mismatch, already-filled file). T1 and T2 both produced byte-identical output to the reference input_gapfill.gcode, confirming the script correctly inserts a gap layer with tool switching between main extruder T4 and separator extruder T1.

## Facts
- Script: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py
- T1: Interactive stdin (answers 4 then 1) inserted Z=6.4 gap layer at line 25075, 420 lines added, 63 layers total (was 62)
- T2: Explicit --z-gap 6.4 produced identical result to T1
- T3: Same tool (--main-tool 4 --tool 4) rejected with exit=1
- T4: Main-tool mismatch (--main-tool 2 with file printing T4) rejected with exit=1
- T5: Rerun on already-filled file rejected: no gap plane found, exit=1
- Byte-compare: t1.gcode == input_gapfill.gcode and t2.gcode == input_gapfill.gcode
- Tool change: T4 -> T1 (separator temp 230), then back to T4
- Donor layer: Z=6.2 at line 24660, 151 extruding moves, types Perimeter/External perimeter

## Concepts
- G-code gap layer insertion
- 3D printing tool change
- CLI input validation
- stdin interactive prompts

## Files
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/t1.gcode`
- `/tmp/multiboard/t2.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`

_Importance: 6 · Confidence: 1_
