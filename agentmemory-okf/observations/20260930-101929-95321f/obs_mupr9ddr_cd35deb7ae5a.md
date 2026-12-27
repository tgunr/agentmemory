---
type: Search
title: Separator extruder selection logic in multiboard_gapfill.py
description: Search for tool/suggestion/argparse patterns in gapfill script
resource: agentmemory://observation/obs_mupr9ddr_cd35deb7ae5a
tags: ["extruder selection", "argparse CLI", "interactive prompt", "search"]
timestamp: 2026-10-01T16:35:21.469393+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 3
confidence: 1
---
# Summary

Search located the separator extruder selection flow and CLI argument definitions in multiboard_gapfill.py. The interactive path suggests a tool index different from preview_tool and prompts via ask_tool; non-interactive runs require --tool. The --tool flag is declared in main() alongside --stride and --z-gap.

## Facts
- File: /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py
- Lines 521-531: separator extruder handling — if opts.tool is None and not interactive, raises FillError; otherwise computes suggestion as first tool index != preview_tool and calls ask_tool(suggestion, 'Separator extruder', cfg)
- Lines 643-654: main() argparse with --tool (int, default None) and --stride/--z-gap options

## Concepts
- extruder selection
- argparse CLI
- interactive prompt

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 3 · Confidence: 1_
