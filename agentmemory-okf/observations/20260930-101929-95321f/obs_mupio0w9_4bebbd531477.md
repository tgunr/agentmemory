---
type: file_edit
title: Updated mode check and added cur_tool assignment in insert_gap_layer.py
description: post_tool_call patch on G-code stacked-prints script
resource: agentmemory://observation/obs_mupio0w9_4bebbd531477
tags: ["G-code post-processing", "relative extrusion (M83)", "PrusaSlicer XL", "patch edit", "file_edit"]
timestamp: 2026-10-01T12:34:48.562620+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A patch modified insert_gap_layer.py so the relative-extrusion mode is evaluated at the donor layer's end Z rather than the original insertion point, and introduced a cur_tool variable assigned to main_tool. The change ensures the M83 relative-E check happens at the correct source position before inserting a gap layer. Lint passed cleanly.

## Facts
- Changed mode lookup from mode_before(lines, insert_at) to mode_before(lines, src['end'])
- Added cur_tool = main_tool after the relative-mode guard
- Patch applied successfully to /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py at line ~326
- Lint status: ok with no output

## Concepts
- G-code post-processing
- relative extrusion (M83)
- PrusaSlicer XL
- patch edit

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/insert_gap_layer.py`

_Importance: 5 · Confidence: 1_
