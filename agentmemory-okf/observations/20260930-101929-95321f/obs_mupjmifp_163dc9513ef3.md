---
type: discovery
title: multiboard_gapfill scan_layers returns z=None, layer_planes yields 0 planes
description: Diagnostic run of gap-fill module against synthetic ABS gcode
resource: agentmemory://observation/obs_mupjmifp_163dc9513ef3
tags: ["G-code parsing", "multiboard gap fill", "stacked print layers", "layer plane grouping", "scan_layers", "layer_planes", "Z height extraction bug", "discovery"]
timestamp: 2026-10-01T13:01:37.613683+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 7
confidence: 1
---
# Summary

A diagnostic one-off script imported the multiboard_gapfill module and ran scan_layers and layer_planes over a synthetic ABS stacked-print G-code file. scan_layers found 95 blocks and correctly populated start line indices and E deltas (7.0, 11.0, 15.0), but the z field is None on all sampled blocks, which cascades into layer_planes returning an empty plane list. This indicates the layer/Z-detection logic in scan_layers does not recognize the file's G1 Z0.20 F720 format (or the ";LAYER:0" comment), so the z value must be parsed from the G1 Z move or the z = 0.2 header before plane grouping can work.

## Facts
- Test script run in /tmp/multiboard using synthetic file synth_abs.gcode
- synth_abs.gcode header: "; synthetic gapless stacked print", M82, G92 E0, T0, "z = 0.2", ";LAYER:0", "G1 Z0.20 F720", "G1 X10 Y10 F1800"
- mg.scan_layers(lines) returned 95 blocks
- First 3 blocks: (start=5, z=None, de=7.0), (start=10, z=None, de=11.0), (start=15, z=None, de=15.0) — z is None for every inspected block
- mg.layer_planes(blocks) returned 0 planes, empty list
- Module imported via sys.path.insert(0, '/Users/davec/.hermes/skills/gcode-stacked-prints/scripts') as multiboard_gapfill
- Exit code 0, no exceptions raised

## Concepts
- G-code parsing
- multiboard gap fill
- stacked print layers
- layer plane grouping
- scan_layers
- layer_planes
- Z height extraction bug

## Files
- `/tmp/multiboard/synth_abs.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 7 · Confidence: 1_
