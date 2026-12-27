---
type: CommandRun
title: Tested multiboard_gapfill.py toolchange and rerun-refusal behavior
description: Ran in /tmp/multiboard against synthetic G-code with M600 and custom modes
resource: agentmemory://observation/obs_mupk5gyc_b103c381e798
tags: ["G-code gap filling", "multiboard printing", "toolchange insertion", "Z-gap plane verification", "commandrun"]
timestamp: 2026-10-01T13:16:21.929336+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The terminal ran multiboard_gapfill.py in M600 and custom toolchange modes on a synthetic G-code file, confirming both modes insert separator-material prompts at the Z=6.4 gap plane and that verification passes. A subsequent run against an already-filled real file correctly refused to reprocess without --stride or --z-gap, exiting with code 1. Temporary output files were cleaned up afterward.

## Facts
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- M600 mode on synth_abs.gcode with --tool 1 --z-gap 6.4 inserted M600 prompts at lines 162 and 170
- Custom mode with --custom-change 'M117 GAP T{tool}; TOOLCHANGE T{tool}' produced M117/TOOLCHANGE lines at lines 162 and 170
- Verify reported plane Z=6.4 present exactly once with extrusion: True for both modes
- Rerun on already-filled r1.gcode refused with: no gap found and no --stride given; exit=1
- Temporary outputs m600.gcode, cust.gcode, x.gcode were removed with rm -f
- Command was security-flagged for mass file deletion but auto-approved

## Concepts
- G-code gap filling
- multiboard printing
- toolchange insertion
- Z-gap plane verification

## Files
- `/tmp/multiboard/synth_abs.gcode`
- `/tmp/multiboard/r1.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
