---
type: FileRead
title: Read main() entry point of multiboard_gapfill.py
description: lines 643-705 of G-code gap-filler script
resource: agentmemory://observation/obs_mupt112e_4accfef5ebdd
tags: ["G-code post-processing", "3D printing stacked objects", "argparse CLI", "fileread"]
timestamp: 2026-10-01T17:24:51.489791+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The observation captured the tail end of multiboard_gapfill.py, specifically the main() function and module entry point. This CLI tool processes G-code to insert retooled separator layers into air gaps between stacked 3D print objects, with extensive argparse options for tool, temperature, fan, layer selection, and output control. It matters because it defines the complete user-facing interface and execution flow of the gap-fill script.

## Facts
- File path: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- main() defines argparse CLI with options: input, --tool, --stride, --z-gap, --temp, --fan, --from-layer, --out, --analyze, --toolchange (T/M600/custom), --custom-change, --dry-run
- Reads input file with errors='replace', calls analyze_text() if --analyze, otherwise process_text(text, opts, interactive=True)
- Catches FillError and exits with 'ERROR: %s'; prints log lines; writes output to _gapfill.gcode suffixed path unless --dry-run
- Total file is 705 lines, 28661 bytes; this read shows the final main() and __name__ guard

## Concepts
- G-code post-processing
- 3D printing stacked objects
- argparse CLI

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 4 · Confidence: 1_
