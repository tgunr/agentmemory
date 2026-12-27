---
type: FileRead
title: Read insert_gap_layer.py gap-fill insertion logic
description: Lines 312-386 of 408 in gcode-stacked-prints script
resource: agentmemory://observation/obs_mupio36x_addf7b2fe412
tags: ["G-code post-processing", "relative extrusion (M83)", "tool change and temperature control", "multiboard gap fill", "fileread"]
timestamp: 2026-10-01T12:34:51.558402+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The observation captured the middle section of insert_gap_layer.py, which constructs G-code insertion blocks to fill vertical gaps between stacked print boards. It validates tool and temperature settings, copies a donor layer shifted by dz, wraps it with separator-tool heat/select/wait commands, then restores the main tool before writing the modified file. This matters because it is the core gap-fill post-processing logic for multiboard PrusaSlicer XL output.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py
- Read shows lines 312-386; total 408 lines, 16056 bytes, truncated at offset 386
- Validates separator tool differs from main extruder, exiting with ERROR if identical
- Builds insertion dict mapping line index to lines to insert for each detected gap
- Selects donor block by Z coordinate within 1e-3 tolerance; requires donor dE > 0.5 extrusion
- Requires M83 relative extrusion mode active at insertion point; otherwise exits with error
- Generates tool-change sequence: heat separator tool (M104), select tool, wait (M109), insert transformed block, restore main tool temp and select back, wait again
- Supports optional fan cooling (M106) on separator layer and dry-run mode that prints but does not write
- Final output writes lines with insertions spliced in at recorded indices to out_path

## Concepts
- G-code post-processing
- relative extrusion (M83)
- tool change and temperature control
- multiboard gap fill

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`

_Importance: 5 · Confidence: 1_
