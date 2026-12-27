---
type: file_edit
title: Improved extruder conflict error message in multiboard_gapfill.py
description: Post-tool-call patch result for gcode-stacked-prints script
resource: agentmemory://observation/obs_mupt2kzj_1989a44740ea
tags: ["gcode stacked prints", "extruder tool label mapping", "FillError exception", "multiboard gap fill", "file_edit"]
timestamp: 2026-10-01T17:26:03.963879+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A patch updated the error raised when the separator extruder equals the main extruder in multiboard_gapfill.py. The old message used raw T%d tool indices; the new message uses tool_label() to print human-readable extruder names and appends a hint mapping tool number to label, making the error more actionable for users. The operation succeeded with clean lint.

## Facts
- Patched /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py at line ~598
- Changed FillError when sep_tool == main_tool to use tool_label(cfg, ...) for descriptive extruder names instead of raw T-digits
- New message adds hint: "(your Extruder %d = %s)" showing tool number and label
- Patch succeeded, lint status ok, no lint output
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- gcode stacked prints
- extruder tool label mapping
- FillError exception
- multiboard gap fill

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 5 · Confidence: 1_
