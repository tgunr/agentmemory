---
type: FileRead
title: Read multiboard_gapfill.py process_text gap logic
description: Lines 440-499 of 702 in a Python G-code gap-filling script
resource: agentmemory://observation/obs_muprqorh_575262d3a73b
tags: ["G-code post-processing", "layer gap detection", "Python CLI script", "3D printing layer planes", "fileread"]
timestamp: 2026-10-01T16:48:49.368457+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The tool read a middle section of the multiboard G-code gap-filling Python script, exposing the core process_text implementation and its gap-selection branches. This matters because it defines how the tool validates layered G-code and chooses layers to fill before generating modifications.

## Facts
- Read /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py from line 440 through 499 of 702 total lines; output was truncated and indicated offset=500 would continue.
- process_text(text, opts, interactive=False) is the core entry point for full G-code strings and returns (new_text, log_lines); it raises FillError on invalid input.
- The function scans layers and planes, computes median layer deltas, and checks for existing multiboard-gap-fill layers to prevent double-filling.
- Gap selection supports explicit --z-gap, auto-detected single-plane gaps, or --stride-generated gaps; multi-plane auto gaps are rejected with guidance to fill one at a time using --z-gap.
- Relevant helpers referenced include scan_layers, layer_planes, detect_gaps, and stride_gaps; --stride is ignored when real gaps are found.

## Concepts
- G-code post-processing
- layer gap detection
- Python CLI script
- 3D printing layer planes

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
