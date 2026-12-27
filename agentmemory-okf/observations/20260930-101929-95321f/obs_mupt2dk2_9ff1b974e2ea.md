---
type: file_edit
title: Updated ask_tool to support T-index and E-number input
description: multiboard_gapfill.py tool selection function
resource: agentmemory://observation/obs_mupt2dk2_9ff1b974e2ea
tags: ["gcode tool selection", "T-index vs E-number conversion", "regex input parsing", "file_edit"]
timestamp: 2026-10-01T17:25:54.334850+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Patched the ask_tool function to accept both T-index (gcode) and E-number (slicer UI) formats for tool selection. The change splits the old single regex into three distinct patterns and updates user-facing messages to explain the relationship between T3 and Extruder 4.

## Facts
- Modified ask_tool() in multiboard_gapfill.py
- Added support for E-number input (slicer number -> T-index conversion with -1 offset)
- Updated regex from [Tt]?\d+ to separate patterns for [Tt]\d+, [Ee]\d+, and bare \d+
- Updated prompt text to clarify T-index = gcode, E-number = slicer UI
- Updated error message to mention --tool N (T-index) or --extruder E (slicer number)
- Lint status: ok

## Concepts
- gcode tool selection
- T-index vs E-number conversion
- regex input parsing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
