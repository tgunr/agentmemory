---
type: file_edit
title: Clarified --stride H semantics and separator placement
description: Docstring update for G-code stacked-print gapfill script
resource: agentmemory://observation/obs_mupk1749_02c8bac9a2cf
tags: ["G-code", "multiboard gapfill", "stride separator placement", "docstring update", "file_edit"]
timestamp: 2026-10-01T13:13:02.792053+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The patch only changes documentation and help text for the --stride option in the G-code multiboard gapfill script. It clarifies that stride is the first-layer Z of object 2 and how separators should be placed relative to object starts and existing gaps.

## Facts
- Patched /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py to update its --stride H help text.
- New --stride H definition: H is the Z where object 2's first layer prints, for example 6.6 when object 1 spans 0.2..6.2.
- Separator placement: directly under each subsequent object's first layer, into an existing air gap when the slicer left one; otherwise shift material from that plane upward one layer height so every object starts exactly on its stride.
- Previous help text described separators at k*stride minus layer_height for every k and shifting material above up one layer height; this was replaced by the direct-under-first-layer wording.
- Patch succeeded and lint status reported ok.

## Concepts
- G-code
- multiboard gapfill
- stride separator placement
- docstring update

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
