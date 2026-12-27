---
type: FileRead
title: Read gcode-stacked-prints SKILL.md documentation
description: Reading gap separator skill docs at /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md
resource: agentmemory://observation/obs_muptcy76_84ade85ad89c
tags: ["gcode gap filler", "stacked prints", "PrusaSlicer", "Cura", "M82 absolute extrusion", "M83 relative extrusion", "G92 E rebase", "separator layer", "fileread"]
timestamp: 2026-10-01T17:34:07.648433+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Read the SKILL.md for the gcode-stacked-prints skill, which documents a Python tool that inserts separator layers into air gaps between vertically stacked 3D printed objects to prevent fusing. The tool handles PrusaSlicer and Cura gcode with both absolute and relative extrusion modes, includes auto gap detection, toolchange strategies, and safety features like non-destructive output and idempotency verification.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md (137 lines, 7722 bytes, truncated at line 60)
- Skill name: gcode-stacked-prints — fills stacked-print air gaps in gcode with a separator layer
- Two entry points: scripts/multiboard_gapfill.py (standalone, PrusaSlicer+Cura, M82/M83) and scripts/insert_gap_layer.py (PrusaSlicer-XL-only, M83 only)
- Main extruder auto-detected from gcode; separator tool chosen via --tool or interactive filament table prompt
- Gap detection order: auto-detect missing plane (jump > 1.5x median spacing), --z-gap Z exact plane, --stride H user object pitch
- --toolchange M600 for single-extruder/MMU; --toolchange custom --custom-change for other printers
- Absolute-E (M82/Cura) wraps copy in G92 E0 / G92 E<restore> rebase lines to keep E stream valid
- Separator tool must differ from main tool; default temp from that tool's ; temperature config block
- Output INPUT_gapfill.gcode, never overwrites input; re-running on already-filled file is refused
- Self-check rescans output and verifies each inserted plane exists exactly once with real extrusion
- scripts/stack_analyze.py COPY.gcode prints per-plane dE/moves table

## Concepts
- gcode gap filler
- stacked prints
- PrusaSlicer
- Cura
- M82 absolute extrusion
- M83 relative extrusion
- G92 E rebase
- separator layer
- air gap

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 5 · Confidence: 1_
