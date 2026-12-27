---
type: CommandRun
title: multiboard_gapfill.py failed on synth_abs.gcode; --analyze succeeded
description: Ran from /tmp/multiboard with --tool 1 --stride 6.6; output file not created
resource: agentmemory://observation/obs_mupjnnb0_984ecbecd46b
tags: ["G-code gap filling", "E-axis rebase", "layer plane detection", "commandrun"]
timestamp: 2026-10-01T13:02:30.585041+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The gap-fill command failed to produce synth_abs_fill.gcode, reporting that no gap was found and no --stride was given even though --stride 6.6 was supplied. Because the output file was never created, the downstream awk seam-check and grep steps failed. The --analyze mode worked independently, reporting 95 layer blocks spanning Z=0.2 to 19 with uniform 0.2 plane spacing and no missing planes.

## Facts
- Script path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Input file: synth_abs.gcode; attempted output: synth_abs_fill.gcode
- Gap-fill mode errored: "no gap found and no --stride given" despite --stride 6.6 being passed
- synth_abs_fill.gcode was not created; subsequent awk and grep on it failed with "No such file or directory"
- --analyze mode succeeded: 95 layer blocks, planes Z=0.2..19, median plane spacing 0.2, no missing planes detected
- Analyze preview showed E-move lines at Z=0.2, 0.4, 0.6, 0.8 with dE values 7.00, 11.00, 15.00, 19.00

## Concepts
- G-code gap filling
- E-axis rebase
- layer plane detection

## Files
- `/tmp/multiboard/synth_abs.gcode`
- `/tmp/multiboard/synth_abs_fill.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
