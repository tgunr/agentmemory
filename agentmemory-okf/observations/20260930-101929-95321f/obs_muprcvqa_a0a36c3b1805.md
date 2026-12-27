---
type: FileRead
title: Read multiboard_gapfill.py main() CLI and gap-fill options
description: Lines 643-702 of the G-code gap-fill script; exposes argparse interface for inserting a retooled lower layer into the air gap between stacked objects
resource: agentmemory://observation/obs_muprcvqa_a0a36c3b1805
tags: ["G-code post-processing", "multi-object stacking", "separator layer insertion", "argparse CLI", "Python scripting", "fileread"]
timestamp: 2026-10-01T16:38:05.212582+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 2
confidence: 1
---
# Summary

The read exposed the CLI entry point of the gap-fill script that inserts a retooled copy of the lower object's top layer into the air gap between stacked objects. It documents options for tool changes, object stride, plane selection, and dry-run/output behavior. This is useful for understanding how to invoke or extend the tool.

## Facts
- Read lines 643-702 (offset 643, limit 60) of /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py; file totals 702 lines and 28,417 bytes.
- main() defines a positional input G-code argument plus options: --tool (extruder number, prompted if omitted), --stride (object pitch: Z where object 2 starts; separators under each object), --z-gap (fill only that plane, shifting material above if occupied), --temp, --fan (M106 S value for separator layer), --from-layer (donor layer Z, default plane just below the gap), --out, --analyze (print layer/planes table and exit), --toolchange (choices T, M600, custom), --custom-change (custom gcode with {tool} placeholder), and --dry-run.
- With --analyze it calls analyze_text(text) and returns; otherwise it builds a SimpleNamespace opts and calls process_text(text, opts, interactive=True), catching FillError to sys.exit with an 'ERROR: ...' message and printing log lines to stdout.
- Output defaults to the input path with '_gapfill.gcode' suffix; --dry-run prints 'dry run: nothing written' and skips writing; successful writes print 'wrote %s'.

## Concepts
- G-code post-processing
- multi-object stacking
- separator layer insertion
- argparse CLI
- Python scripting

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 2 · Confidence: 1_
