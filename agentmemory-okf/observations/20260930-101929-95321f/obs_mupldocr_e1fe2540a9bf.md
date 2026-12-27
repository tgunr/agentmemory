---
type: FileRead
title: Read multiboard_gapfill.py lines 596-655
description: G-code stacked-prints gap-fill script
resource: agentmemory://observation/obs_mupldocr_e1fe2540a9bf
tags: ["G-code post-processing", "3D printing gap fill", "Python argparse CLI", "fileread"]
timestamp: 2026-10-01T13:50:44.613546+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

Read the tail of multiboard_gapfill.py, revealing the output assembly and self-verification logic of the stacked-print gap-filler, plus the start of its CLI entry point. The script inserts a retooled separator layer into air gaps between 3D-printed objects and validates that every gap plane appears exactly once with sufficient extrusion.

## Facts
- Read lines 596-655 of /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py (file is 706 lines, 28630 bytes, truncated at line 655)
- Code logs insertion details: donor layer Z, fill layer Z shift, toolchange T source->target, and insert line position
- Output assembly extends lines with insertions/replacements at mapped indices, then joins into new_text
- Self-check rescans output blocks and raises FillError if any gap plane Z is missing or has dE <= 0.5
- main() uses argparse with positional input and optional --tool (int) and --stride (float) arguments

## Concepts
- G-code post-processing
- 3D printing gap fill
- Python argparse CLI

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
