---
type: FileRead
title: Read gcode-stacked-prints skill documentation
description: /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md
resource: agentmemory://observation/obs_mupk5mwf_c592ee2eae67
tags: ["gcode stacked print gap separator", "insert_gap_layer.py", "PrusaSlicer multiboard toolchange", "M83 relative extrusion", "fileread"]
timestamp: 2026-10-01T13:16:29.865413+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Read the SKILL.md for the gcode-stacked-prints skill, which documents a toolchain for inserting sacrificial separator layers into PrusaSlicer-stacked gcode to prevent fused objects. The skill covers the insert_gap_layer.py script, its validation rules, Prusa XL file format facts (M83, toolchange syntax, layer anchors), and a six-step workflow with pitfalls around local copies and single-plane gaps.

## Facts
- Skill name: gcode-stacked-prints — fills stacked-print air gaps in gcode with a separator layer
- scripts/insert_gap_layer.py detects missing Z planes (gap > 1.5x median plane spacing), copies lower object's top layer block into the gap, wraps it in toolchanges for a different extruder
- CLI: python3 scripts/insert_gap_layer.py INPUT.gcode [--main-tool N] --tool N [--temp S] [--fan S] [--z-gap Z] [--from-layer Z] [--out OUT] [--dry-run]
- Output is INPUT_gapfill.gcode (non-destructive); re-running on already-filled file is refused; self-check verifies inserted plane has real extrusion
- Prusa XL facts: M83 relative extrusion (refuses M82), toolchange T<n> S1 L0 D0, layers anchor on ;LAYER_CHANGE + ;Z:<h>, upper first layer typed ;TYPE:Overhang perimeter
- Workflow uses scripts/stack_analyze.py to locate gap and verify fill; run on local copy, copy result back to share afterwards

## Concepts
- gcode stacked print gap separator
- insert_gap_layer.py
- PrusaSlicer multiboard toolchange
- M83 relative extrusion

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 4 · Confidence: 1_
