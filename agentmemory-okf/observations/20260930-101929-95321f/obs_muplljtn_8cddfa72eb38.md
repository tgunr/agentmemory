---
type: file_edit
title: Refactor gap-fill E-anchoring in multiboard_gapfill.py
description: Replaced fixed G92 E0 rebase/restore with dynamic last-E re-anchor; simplified transform_block signature
resource: agentmemory://observation/obs_muplljtn_8cddfa72eb38
tags: ["G-code gap filling", "E-extrusion anchoring", "G92", "transform_block", "file_edit"]
timestamp: 2026-10-01T13:56:51.993473+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A patch refactored the gap-fill extrusion logic in multiboard_gapfill.py, replacing hardcoded G92 E0 rebase and restore commands with a dynamic G92 re-anchor based on the last E position before the gap-fill block's start. The transform_block function signature was simplified by dropping relative and e_offset_start parameters, and its unused _phys/_off return values were removed. Lint passed cleanly.

## Facts
- Modified /Users/davec/.heraves/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Removed G92 E0 ; gap-fill E rebase and G92 E%s ; gap-fill E restore for main flow commands
- Added e_start = last_e_before(lines, src['start']) with 0.0 fallback and G92 E%s ; gap-fill E re-anchor (absolute E)
- Simplified transform_block calls from (block, dz, relative=True/False, e_offset_start=0.0) to (block, dz)
- Removed _phys, _off unpacking from transform_block return values
- Patch applied successfully; lint status ok

## Concepts
- G-code gap filling
- E-extrusion anchoring
- G92
- transform_block

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
