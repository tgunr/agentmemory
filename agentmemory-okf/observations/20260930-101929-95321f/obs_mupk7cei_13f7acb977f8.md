---
type: Observation
title: gcode-stacked-prints skill: stacked-print gap separator
description: Tool view output describing gcode gap-filling engine and Cura/PrusaSlicer integration
resource: agentmemory://observation/obs_mupk7cei_13f7acb977f8
tags: ["gcode post-processing", "3D printing slicer gap fill", "Cura post-processing script", "PrusaSlicer multi-tool", "absolute vs relative extrusion (M82/M83)", "observation"]
timestamp: 2026-10-01T13:17:49.576953+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The skill view returned full documentation for gcode-stacked-prints, a gcode post-processing tool that inserts separator layers into air gaps between vertically stacked 3D prints. It covers both the standalone Python engine and a Cura post-processing plugin, with support for relative and absolute extrusion, auto-detection of missing Z planes, and idempotent non-destructive output.

## Facts
- Skill name: gcode-stacked-prints; description: Fill stacked-print air gaps in gcode with a separator layer
- Two entry points: scripts/multiboard_gapfill.py (standalone, PrusaSlicer and Cura, M83 and M82) and scripts/insert_gap_layer.py (PrusaSlicer-XL-only, M83 only)
- CLI: python3 scripts/multiboard_gapfill.py INPUT.gcode --tool N [--stride H] [--z-gap Z] [--temp S] [--fan S] [--from-layer Z] [--out OUT] [--dry-run] [--analyze] [--toolchange {T,M600,custom}]
- Main extruder auto-detected; separator tool chosen via --tool or interactive prompt; tool must differ from main tool (validated)
- Gap detection: auto-detect missing plane (jump > 1.5x median plane spacing), --z-gap Z exact plane, or --stride H user-specified object pitch
- Absolute-E (M82/Cura) support wraps copy in G92 E0 / G92 E<restore> rebase lines
- Output: INPUT_gapfill.gcode, never overwrites input; re-running on filled file refused (idempotent); self-check rescans output
- Cura deployment: scripts/MultiboardGapFill.py is a single-file stdlib-only post-processing Script; ships to …/cura/<version>/plugins/PostProcessing/scripts/
- scripts/stack_analyze.py COPY.gcode prints per-plane dE/moves table for gap location and verification
- Default separator temp from file's ; temperature config block; --fan 255 recommended for PLA under PETG
- --toolchange M600 for single-extruder/MMU; --toolchange custom --custom-change '...{tool}...' for other toolchanges

## Concepts
- gcode post-processing
- 3D printing slicer gap fill
- Cura post-processing script
- PrusaSlicer multi-tool
- absolute vs relative extrusion (M82/M83)

## Files
- `scripts/multiboard_gapfill.py`
- `scripts/insert_gap_layer.py`
- `scripts/MultiboardGapFill.py`
- `scripts/stack_analyze.py`

_Importance: 5 · Confidence: 1_
