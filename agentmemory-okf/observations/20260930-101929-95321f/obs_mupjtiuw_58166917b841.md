---
type: CommandRun
title: Gapfill regression passed but synthetic absolute-E test failed self-check
description: /tmp/multiboard gapfill test: R1 byte-identical, D failed at plane Z=13 with unequal dE blocks
resource: agentmemory://observation/obs_mupjtiuw_58166917b841
tags: ["G-code gapfill generation", "absolute E axis extrusion mode", "layer plane self-check", "separator insertion stride", "regression testing / byte-identical output", "commandrun"]
timestamp: 2026-10-01T13:07:04.755635+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

The agent ran a two-part gapfill verification: a regression on a real G-code file that passed byte-identically, and a new synthetic gapless absolute-E test that exposed a self-check failure at plane Z=13 with two separator blocks having unequal extrusion deltas (518.00 vs 259.00). This indicates a bug in separator insertion for absolute-E mode, likely related to stride handling or block parity, requiring inspection of d.gcode.

## Facts
- R1 regression using input.gcode with --tool 1 produced 48855 lines (420 added) across 63 layers (was 62), and plane Z=6.4 was verified present exactly once with extrusion: True.
- r1.gcode was byte-identical to the verified build input_gapfill.gcode (cmp reported "R1 OK: byte-identical"), confirming no regression on the real file.
- Synthetic test D (gapless absolute-E, --stride 6.6, 2 objects expected 2 separators) self-check FAILED for plane Z=13: found 2 blocks with dE=['518.00', '259.00'] instead of the expected equal extrusion values.
- Command exited with code 1 after printing "ERROR: SELF-CHECK FAILED for plane Z=13 ... inspect the output!"
- Tool used: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py; working dir /tmp/multiboard.

## Concepts
- G-code gapfill generation
- absolute E axis extrusion mode
- layer plane self-check
- separator insertion stride
- regression testing / byte-identical output

## Files
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/tmp/multiboard/r1.gcode`
- `/tmp/multiboard/synth_abs.gcode`
- `/tmp/multiboard/d.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 6 · Confidence: 1_
