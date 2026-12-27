---
type: FileRead
title: Read multiboard_gapfill.py gap-fill logic (lines 506-570)
description: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mupt1b25_1fbe592c514f
tags: ["G-code post-processing", "stacked 3D printing", "Z-shift / layer shifting", "donor layer extrusion", "fileread"]
timestamp: 2026-10-01T17:25:04.440718+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The agent read the middle section of multiboard_gapfill.py, exposing the core gap-filling algorithm: auto-detecting the main extruder, letting the user choose a separator extruder, planning cumulative Z-shifts across stacked layer blocks, and building per-gap donor insertions with bounds checks. This is implementation logic for a G-code post-processor that inserts separator layers between stacked 3D prints.

## Facts
- Read lines 506-570 of 710 total lines from multiboard_gapfill.py
- Code auto-detects main extruder via active_tool() on the first source layer block at z_first
- Separator extruder is chosen via --tool flag or interactive ask_tool() prompt, defaulting to a tool different from preview_tool
- Separator Z-shift plan accumulates med shifts from shift_planes; blocks at/above each plane are shifted via shift_block_z() and recorded in line_map
- Per-gap insertions compute sep_out as sep_in plus cumulative shift from boundaries below, then locate donor source blocks matching z_src within 1e-3
- FillError is raised when no layer block exists at donor Z or when multiple blocks share the donor Z

## Concepts
- G-code post-processing
- stacked 3D printing
- Z-shift / layer shifting
- donor layer extrusion

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
