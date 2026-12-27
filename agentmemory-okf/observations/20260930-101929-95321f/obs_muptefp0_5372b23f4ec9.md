---
type: Observation
title: Viewed gcode-stacked-prints skill documentation
description: post_tool_call hook for skill_view with name gcode-stacked-prints
resource: agentmemory://observation/obs_muptefp0_5372b23f4ec9
tags: ["gcode post-processing", "stacked prints / multiboard gap fill", "3D printing slicer gap filling", "PrusaSlicer / Cura gcode", "absolute vs relative extrusion (M82 / M83)", "tool change (M600, T)", "observation"]
timestamp: 2026-10-01T17:35:16.976746+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The agent viewed the documentation for the gcode-stacked-prints skill, which provides tools to fill air gaps between vertically stacked 3D prints in gcode by inserting a separator layer. The skill covers both a standalone Python CLI and a Cura post-processing plugin, with options for tool selection, gap detection strategies, temperature/fan control, and tool changes (M600 or custom). This matters because it defines a reusable capability for preventing fused stacked prints in PrusaSlicer and Cura gcode.

## Facts
- Skill name: gcode-stacked-prints; description: Fill stacked-print air gaps in gcode with a separator layer.
- Two entry points: scripts/multiboard_gapfill.py (standalone, PrusaSlicer and Cura, M83/M82) and scripts/insert_gap_layer.py (original PrusaSlicer-XL-only, M83 only).
- CLI: python3 scripts/multiboard_gapfill.py INPUT.gcode --tool N [--stride H] [--z-gap Z] [--temp S] [--fan S] [--from-layer Z] [--out OUT] [--dry-run] [--analyze] [--toolchange {T,M600,custom}]
- Main extruder is auto-detected from gcode; separator tool selected via --tool N (T-index) or --extruder E (1-based slicer style, Extruder E = T(E-1)).
- Gap location methods: auto-detect missing plane (jump > 1.5x median plane spacing), --z-gap Z exact plane (fills empty plane or duplicates existing layer and shifts material up), and --stride H user-specified object pitch.
- --toolchange M600 for single-extruder/MMU; --toolchange custom --custom-change '...' for other setups.
- Separator tool must differ from main tool; default temp from that tool's ; temperature config block; output written to INPUT_gapfill.gcode (non-destructive).
- Re-running on already-filled file is refused; self-check rescans output verifying each inserted plane exists exactly once with real extrusion.
- scripts/stack_analyze.py COPY.gcode prints per-plane dE/moves table for gap location and fill verification.
- Cura deployment: scripts/MultiboardGapFill.py contains the whole engine plus a Cura post-processing Script wrapper (stdlib only); installed in …/cura/<version>/plugins/PostProcessing/scripts/.

## Concepts
- gcode post-processing
- stacked prints / multiboard gap fill
- 3D printing slicer gap filling
- PrusaSlicer / Cura gcode
- absolute vs relative extrusion (M82 / M83)
- tool change (M600, T)

## Files
- `scripts/multiboard_gapfill.py`
- `scripts/insert_gap_layer.py`
- `scripts/stack_analyze.py`
- `scripts/MultiboardGapFill.py`

_Importance: 5 · Confidence: 1_
