---
type: discovery
title: gcode-stacked-prints skill: fill stacked-print air gaps with separator layer
description: PrusaSlicer/Cura multiboard stacked prints gap-fill tooling
resource: agentmemory://observation/obs_muplry5a_f99b2e3ca78d
tags: ["stacked prints gap fill", "gcode post-processing", "PrusaSlicer", "Cura", "multiboard", "separator layer", "discovery"]
timestamp: 2026-10-01T14:01:50.493635+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

Viewed the gcode-stacked-prints skill describing tools to fill air gaps between vertically stacked 3D prints with a separator layer. It covers standalone and Cura post-processing entry points, gap detection strategies, tool-change modes, absolute-E handling, and safety/idempotency guarantees.

## Facts
- Skill provides scripts/multiboard_gapfill.py (standalone, PrusaSlicer+Cura, M83/M82) and scripts/insert_gap_layer.py (PrusaSlicer-XL-only, M83)
- CLI: python3 scripts/multiboard_gapfill.py INPUT.gcode --tool N [--stride H] [--z-gap Z] [--temp S] [--fan S] [--from-layer Z] [--out OUT] [--dry-run] [--analyze] [--toolchange {T,M600,custom}]
- Main extruder auto-detected from gcode; only separator extruder chosen via --tool or interactive prompt
- Gap detection order: auto-detect missing plane (jump >1.5x median spacing); --z-gap Z exact plane (fills empty plane or duplicates occupied layer and shifts material above); --stride H user pitch with separators under each object start
- --toolchange M600 for single-extruder/MMU; custom uses --custom-change template with {tool}
- Absolute-E (M82/Cura) wraps copied layer in G92 E0 / G92 E<restore> rebase lines
- Separator tool must differ from main tool (validated); default temp from config block ; temperature
- --fan 255 recommended for PLA separators under PETG
- Output INPUT_gapfill.gcode, never overwrites input; re-running refused (idempotent)
- Self-check rescans output verifying each inserted plane exists once with real extrusion
- scripts/stack_analyze.py prints per-plane dE/moves table for gap location/verification
- Cura deployment: scripts/MultiboardGapFill.py single-file engine+wrapper, drop into plugins/PostProcessing/scripts/, settings: separator extruder, object stride (0=auto), exact gap Z, separator temp (0=file's own), fan 0-255, toolchange T/M600/custom
- On validation error Cura wrapper logs and returns original gcode

## Concepts
- stacked prints gap fill
- gcode post-processing
- PrusaSlicer
- Cura
- multiboard
- separator layer

## Files
- `scripts/multiboard_gapfill.py`
- `scripts/insert_gap_layer.py`
- `scripts/stack_analyze.py`
- `scripts/MultiboardGapFill.py`

_Importance: 6 · Confidence: 1_
