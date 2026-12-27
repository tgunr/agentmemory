---
type: FileRead
title: Read multiboard_gapfill.py help documentation
description: Lines 23-37 of 702-line gcode stacked prints script
resource: agentmemory://observation/obs_mupsqru6_773e5df709b5
tags: ["gcode gapfill", "multiboard printing", "extrusion mode M82 M83", "CLI tool", "Python script", "fileread"]
timestamp: 2026-10-01T17:16:52.971592+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Read the usage documentation section of multiboard_gapfill.py, which describes a Python script for gap filling in multiboard/gcode stacked prints. The script auto-detects the main extruder, lets the user choose the separator extruder, handles both relative (M83) and absolute (M82) extrusion modes, and accepts many CLI options for controlling tool changes, temperatures, fan, and layer ranges. Output was truncated at line 37 of 702.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Read offset 23, limit 15, showing lines 23-37; output truncated, hint says use offset=38 to continue
- File is 702 lines total, 28428 bytes, not binary, not image
- Main extruder is auto-detected from gcode; only separator extruder is chosen via --tool or interactive prompt showing the file's filament table
- M83 relative E (PrusaSlicer XL): E deltas copy verbatim
- M82 / absolute E (Cura default): copied block rebased with G92 E0 ... G92 E<restore> so original absolute E stream stays valid
- Usage: multiboard_gapfill.py INPUT.gcode [--tool N] [--stride H] [--z-gap Z] [--temp S] [--fan S] [--from-layer Z] [--out OUT] [--dry-run] [--analyze] [--toolchange {T,M600,custom}] [--custom-change GCODE]

## Concepts
- gcode gapfill
- multiboard printing
- extrusion mode M82 M83
- CLI tool
- Python script

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
