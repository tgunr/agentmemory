---
type: Error
title: Tap test D fails: synthetic gapless M82 file rejected by gapfill script
description: Test C passed byte-identical after per-gap refactor; test D errored "too few layer planes"
resource: agentmemory://observation/obs_mupjm6jp_93cdf366857a
tags: ["gcode gap fill", "stacked prints", "absolute extrusion mode M82", "layer plane detection", "byte-identical regression test", "gcode E rebase", "synthetic gcode test fixture", "error"]
timestamp: 2026-10-01T13:01:22.185594+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The per-gap refactor in multiboard_gapfill.py was verified safe: rerunning on the real input.gcode with --tool 1 produced output byte-identical to the previous baseline. However, the new synthetic gapless absolute-E test (95 layers, stride 6.6) is rejected by the script's layer-plane detection ("too few layer planes"), so the absolute-E rebase/restore seam verification could not run. The synthetic generator needs Z gap structure (or the plane detector needs relaxing) to exercise the M82 path.

## Facts
- Test C: rerunning multiboard_gapfill.py on input.gcode with --tool 1 produced c.gcode byte-identical to input_gapfill.gcode ("still identical"), confirming the per-gap refactor did not change output.
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py; working dir /tmp/multiboard.
- Test D generated synth_abs.gcode: 95 layers (z 0.2 to 19.0 step 0.2), M82 absolute E, G92 E0, continuous planes (each layer ends at Z then next G1 Z with X10 Y10 move), no Z gaps, tool T0, M104 S0 at end.
- Running python3 $SK synth_abs.gcode --tool 1 --stride 6.6 --out synth_abs_fill.gcode failed with: "ERROR: too few layer planes - not a layered gcode file?"
- synth_abs_fill.gcode was never created, so the seam check grep for 'gap-fill E' failed with "No such file or directory".
- Overall shell exit_code 0 because the echo/grep chain masked the script failure.

## Concepts
- gcode gap fill
- stacked prints
- absolute extrusion mode M82
- layer plane detection
- byte-identical regression test
- gcode E rebase
- synthetic gcode test fixture

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/c.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/tmp/multiboard/synth_abs.gcode`
- `/tmp/multiboard/synth_abs_fill.gcode`

_Importance: 5 · Confidence: 1_
