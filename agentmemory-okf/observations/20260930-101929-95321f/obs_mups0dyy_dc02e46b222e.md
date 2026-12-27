---
type: FileRead
title: Read multiboard_gapfill.py CLI and entry point
description: Lines 643-702 of 702 in /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
resource: agentmemory://observation/obs_mups0dyy_dc02e46b222e
tags: ["argparse CLI", "gcode gapfill", "stacked prints", "fileread"]
timestamp: 2026-10-01T16:56:21.940243+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

This read captured the script's command-line interface and execution flow. It shows how user options are parsed into a SimpleNamespace and passed to process_text, with dry-run and analysis modes controlling output behavior.

## Facts
- main() defines an argparse CLI with input path plus options for tool, stride, z-gap, temp, fan, from-layer, output, analyze, toolchange mode, custom toolchange, and dry-run.
- With --analyze, it prints analyze_text(text) and exits without processing.
- Otherwise it builds an opts SimpleNamespace and calls process_text(text, opts, interactive=True), catching FillError and exiting with an error.
- Unless --dry-run is set, output defaults to the input basename with _gapfill.gcode appended.

## Concepts
- argparse CLI
- gcode gapfill
- stacked prints

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
