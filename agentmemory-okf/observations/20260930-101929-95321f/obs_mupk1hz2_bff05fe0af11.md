---
type: Error
title: multiboard_gapfill.py crashes with KeyError: 'below'
description: Running gapfill tests on real and synthetic GCode files
resource: agentmemory://observation/obs_mupk1hz2_bff05fe0af11
tags: ["GCode gapfill processing", "KeyError exception handling", "shell script error propagation without set -e", "error"]
timestamp: 2026-10-01T13:13:16.858828+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The gapfill script was run against three test cases. Both R1 and D crashed at line 513 in process_text because gap_list[0] lacks a 'below' key, causing a KeyError. Despite the crash, the R1 cmp step reported byte-identical output (likely from a stale r1.gcode). The D2 test could not run because synth_gapped.gcode is missing.

## Facts
- Script: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Error at line 513 in process_text: `else gap_list[0]['below'])` raises KeyError: 'below'
- R1 test (input.gcode --tool 1) crashed but shell continued; cmp reported byte-identical vs input_gapfill.gcode
- D test (synth_abs.gcode --tool 1 --stride 6.6) crashed with same KeyError: 'below'
- D2 test (synth_gapped.gcode) failed with FileNotFoundError: synth_gapped.gcode does not exist
- Shell did not use `set -e`, so subsequent commands ran despite Python tracebacks

## Concepts
- GCode gapfill processing
- KeyError exception handling
- shell script error propagation without set -e

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 6 · Confidence: 1_
