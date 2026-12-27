---
type: FileRead
title: Read multiboard_gapfill.py separator tool and Z-shift logic
description: Lines 534-583 of 752 in gap-fill script for stacked prints
resource: agentmemory://observation/obs_mupt9ucq_25f33c982f7f
tags: ["G-code post-processing", "separator extruder selection", "Z-shift planning", "stacked prints", "gap fill", "fileread"]
timestamp: 2026-10-01T17:31:42.695048+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

The read_file tool extracted lines 534-583 from multiboard_gapfill.py, exposing the separator extruder selection logic and Z-shift plane calculation used in stacked-print gap filling. The script auto-detects the main extruder from the donor layer, validates user-specified separator tools against the nozzle diameter config, and builds shift planes from gap entries marked for shifting to apply whole-block Z offsets.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Main extruder is auto-detected from the first layer block at the donor Z
- Separator extruder accepts --tool (T-index) or --extruder (slicer E where T = E-1), but not both
- Interactive mode prompts for separator tool when neither flag is given
- Separator tool is validated against the nozzle_diameter config list length
- shift_planes collects g['sep_in'] from gap_list entries where g['shift'] is true
- line_map maps line indices to replacement lines for whole blocks, not just anchor lines
- Z-shift accumulates med values for blocks where b['z'] >= shift_plane - 1e-6

## Concepts
- G-code post-processing
- separator extruder selection
- Z-shift planning
- stacked prints
- gap fill

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
