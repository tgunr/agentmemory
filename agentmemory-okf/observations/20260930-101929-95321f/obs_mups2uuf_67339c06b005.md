---
type: Search
title: Search extruder/tool selection references in multiboard_gapfill.py
description: Located tool_label, ask_tool, auto-detection, and separator/main comparison logic
resource: agentmemory://observation/obs_mups2uuf_67339c06b005
tags: ["G-code stacked prints", "extruder selection", "multiboard gap fill", "search"]
timestamp: 2026-10-01T16:58:17.124128+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The search found the relevant tool-selection code paths, including auto-detection of the main extruder, interactive separator selection, and the validation that prevents using the same extruder for both roles.

## Facts
- Pattern matched 25 occurrences in /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- tool_label is defined at line 265
- ask_tool is defined at line 291
- main extruder is auto-detected at line 516
- separator extruder is requested via ask_tool at line 529
- sep_tool == main_tool raises FillError at line 577

## Concepts
- G-code stacked prints
- extruder selection
- multiboard gap fill

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
