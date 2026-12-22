---
type: file_edit
title: Updated gcode gap-fill tool documentation in SKILL.md
description: Patch to /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md
resource: agentmemory://observation/obs_mupk5u1p_7080e3ad359e
tags: ["gcode post-processing", "multiboard gap fill", "Cura post-processing plugin", "M82/M83 extrusion modes", "file_edit"]
timestamp: 2026-10-01T13:16:39.126385+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Documentation was patched to describe a refactored gcode gap-fill engine with two CLI entry points and a Cura post-processing plugin. The new standalone tool auto-detects the main extruder, supports both relative and absolute extrusion modes, and adds stride-based multi-object placement plus idempotency and self-check safeguards.

## Facts
- Replaced single-tool docs for scripts/insert_gap_layer.py with two entry points: scripts/multiboard_gapfill.py (standalone) and scripts/insert_gap_layer.py (original PrusaSlicer-XL-only variant)
- multiboard_gapfill.py supports PrusaSlicer and Cura gcode, M83 relative E and M82 absolute E; main extruder is auto-detected, only separator is chosen via --tool or interactive prompt
- Gap location order: auto-detect missing plane (jump > 1.5x median plane spacing), --z-gap Z, or --stride H for multi-object pitch placement
- --toolchange options: T, M600 (single-extruder/MMU), or custom with --custom-change; absolute-E inserts wrapped in G92 E0 / G92 E<restore> rebase lines
- Output written to INPUT_gapfill.gcode (non-destructive); re-running on already-filled file is refused (idempotent); self-check verifies each inserted plane exists exactly once with real extrusion
- Added Cura deployment section: scripts/MultiboardGapFill.py is a single stdlib-only file combining engine + Cura post-processing Script wrapper, dropped into …/cura/<version>/plugins/PostProcessing/scripts/
- scripts/stack_analyze.py COPY.gcode prints per-plane dE/moves table used to locate and verify the gap fill

## Concepts
- gcode post-processing
- multiboard gap fill
- Cura post-processing plugin
- M82/M83 extrusion modes

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 5 · Confidence: 1_
