---
type: file_edit
title: Updated extruder selection docs in SKILL.md
description: gcode-stacked-prints skill documentation patch
resource: agentmemory://observation/obs_muptd1np_e2bea55b4128
tags: ["gcode extruder selection", "documentation patch", "T-index vs slicer extruder numbering", "file_edit"]
timestamp: 2026-10-01T17:34:12.129209+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A patch updated the SKILL.md documentation to clarify extruder/tool selection for the gcode-stacked-prints skill. The main extruder remains auto-detected; only the separator tool is chosen, now with explicit support for both gcode T-index (--tool N) and slicer-style 1-based extruder numbers (--extruder E), plus interactive prompt acceptance of multiple input forms.

## Facts
- Modified /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md via patch tool
- Changed bullet from "--tool, or interactive prompt showing the file's filament table" to explaining --tool N (gcode T-index) and --extruder E (slicer-style 1-based)
- Documented that Extruder E = T(E-1), e.g. --extruder 4 = T3
- No-arg prompt accepts T3, E4, or bare 3 (= T3)
- Patch succeeded; lint skipped for .md files

## Concepts
- gcode extruder selection
- documentation patch
- T-index vs slicer extruder numbering

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 4 · Confidence: 1_
