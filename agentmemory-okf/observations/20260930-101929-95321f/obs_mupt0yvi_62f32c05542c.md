---
type: file_edit
title: Clarify extruder T-index vs E-index numbering in multiboard_gapfill.py
description: Updated separator tool documentation to explain 0-based gcode tools vs 1-based slicer UI
resource: agentmemory://observation/obs_mupt0yvi_62f32c05542c
tags: ["CLI flag documentation", "T-index vs E-index extruder numbering", "gcode tool numbering", "file_edit"]
timestamp: 2026-10-01T17:24:48.651091+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

A documentation comment in multiboard_gapfill.py was expanded to explicitly disambiguate extruder numbering between 0-based gcode tool indices (T-index) and 1-based slicer UI extruder numbers (E-index). This matters because users select the separator tool via --tool or --extruder flags, and mixing up the indexing would choose the wrong tool.

## Facts
- Edited /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py via patch tool
- Replaced vague extruder description with detailed numbering explanation: gcode tools are 0-based (T0..Tn), slicer UI is 1-based (Extruder N = T(N-1))
- --tool N selects TN; --extruder E selects E = T+1; interactive prompt shows both (e.g. "Extruder 4 (T3)") and accepts T3 or E4
- Patch succeeded; lint status ok

## Concepts
- CLI flag documentation
- T-index vs E-index extruder numbering
- gcode tool numbering

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
