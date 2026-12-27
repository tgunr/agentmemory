---
type: FileRead
title: Read multiboard_gapfill.py lines 500-576
description: Core gap-fill orchestration and donor/separator placement logic
resource: agentmemory://observation/obs_mups0dyz_778a16f3aaba
tags: ["G-code gap filling", "layer blocks", "tool changes", "Z-shift planning", "donor layer", "fileread"]
timestamp: 2026-10-01T16:56:21.939532+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

This section of the script handles the main orchestration after gap detection: it validates inputs, detects the main extruder, selects the separator extruder, plans cumulative Z shifts, and prepares per-gap donor-layer insertions. The code also enforces donor-layer existence, uniqueness, and non-empty extrusion before modifying output.

## Facts
- Read /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py at offset 500 with limit 90.
- Raises FillError when no gap list exists and no --stride or --z-gap option is provided.
- Auto-detects the main extruder from the donor layer block end, defaulting to tool 0 if no T command is found.
- Parses printer config and computes the toolchange suffix before selecting the separator extruder.
- When opts.tool is omitted, prompts for a separator extruder using a suggested tool different from the preview tool.
- Builds shift_planes and rewrites layer blocks at or above each shift boundary into line_map.
- For each gap, computes separator output Z from sep_in plus cumulative shifts below it.
- Validates that the donor layer block exists, is unambiguous, and has extrusion before insertion.
- Determines insertion point at the donor block end and detects the active main tool there.

## Concepts
- G-code gap filling
- layer blocks
- tool changes
- Z-shift planning
- donor layer

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
