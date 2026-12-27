---
type: file_edit
title: Expanded --z-gap documentation in SKILL.md
description: Clarified duplicate-layer behavior for contiguous stacks
resource: agentmemory://observation/obs_muplp68d_e9390bbe8a33
tags: ["gcode stacked prints", "z-gap separator behavior", "layer duplication", "file_edit"]
timestamp: 2026-10-01T13:59:41.001547+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Updated the SKILL.md gap-location section to fully document --z-gap Z semantics, distinguishing empty-plane fill-in-place from occupied-plane layer duplication with upward shift. This clarifies how separators sit directly atop the lower object in contiguous stacks.

## Facts
- File modified: /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md
- Replaced 2-line description of --z-gap Z with 8-line detailed explanation
- Empty plane (slicer air gap): filled in place with separator material
- Occupied plane (contiguous stack): that layer is duplicated in separator material, material at/above shifted up one layer height
- Separator ends up directly on top of lower object; next object starts one layer higher
- Example: --z-gap 6.6 prints 6.2 top layer in main material, again at 6.6 in separator material, starts object 2 at 6.8

## Concepts
- gcode stacked prints
- z-gap separator behavior
- layer duplication

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 4 · Confidence: 1_
