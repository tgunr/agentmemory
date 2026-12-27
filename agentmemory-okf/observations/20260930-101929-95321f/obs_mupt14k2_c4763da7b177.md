---
type: file_edit
title: Added --extruder CLI argument and updated --tool help text
description: multiboard_gapfill.py separator tool argument improvements
resource: agentmemory://observation/obs_mupt14k2_c4763da7b177
tags: ["argparse CLI arguments", "gcode stacked prints separator tool", "T-index vs extruder numbering", "file_edit"]
timestamp: 2026-10-01T17:24:56.015569+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A patch updated the CLI argument definitions in multiboard_gapfill.py, refining the --tool help text to describe T-index separator tools and adding a --extruder alias for 1-based slicer-style extruder numbers where --extruder N equals --tool N-1. The change improves documentation clarity and provides an alternative argument style for specifying the separator extruder.

## Facts
- Modified /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py around line 649
- Changed --tool help from 'extruder for the separator layer (asked if omitted)' to 'separator tool as T-index, e.g. --tool 3 = T3. (Kept verbatim in prompts and docs.)'
- Added new --extruder argument (type=int, dest='extruder') for slicer-style 1-based extruder numbering, e.g. --extruder 4 = T3, equivalent to --tool N-1
- Patch applied successfully; lint status OK

## Concepts
- argparse CLI arguments
- gcode stacked prints separator tool
- T-index vs extruder numbering

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
