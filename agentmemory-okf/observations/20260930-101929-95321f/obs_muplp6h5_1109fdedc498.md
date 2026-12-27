---
type: file_edit
title: Update SKILL.md gapless M82 validation bullet
description: Doc edit in gcode-stacked-prints skill validation notes
resource: agentmemory://observation/obs_muplp6h5_1109fdedc498
tags: ["gcode stacked prints", "M82 extrusion mode", "E deltas across seams", "validation notes", "file_edit"]
timestamp: 2026-10-01T13:59:41.318565+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

A single bullet in the gapless M82 synthetic validation section was reworded to report per-move E delta correctness across seams instead of G92 E rebase/restore pair validity. No code or other documentation changed.

## Facts
- Modified /Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md around line 132
- Replaced "G92 E rebase/restore pairs (E64/E128) valid." with "per-move E deltas correct across seams."
- Surrounding bullets unchanged: separators at 6.4 and 13.0, cumulative +0.2/+0.4 shifts, every object starts on its stride

## Concepts
- gcode stacked prints
- M82 extrusion mode
- E deltas across seams
- validation notes

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/SKILL.md`

_Importance: 3 · Confidence: 1_
