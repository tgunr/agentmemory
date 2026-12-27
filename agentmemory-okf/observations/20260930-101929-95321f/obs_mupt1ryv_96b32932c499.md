---
type: file_edit
title: Add --extruder option and tool bounds validation to multiboard_gapfill.py
description: Post-tool-call patch output for multiboard_gapfill.py
resource: agentmemory://observation/obs_mupt1ryv_96b32932c499
tags: ["CLI argument handling (--tool / --extruder)", "gcode-stacked-prints", "Python variable binding / reportUnboundVariable", "file_edit"]
timestamp: 2026-10-01T17:25:26.357814+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

A patch edit updated separator extruder selection logic in multiboard_gapfill.py to accept either --tool (T-index) or --extruder (slicer number, T=E-1), reject both together, validate the chosen tool index against available nozzles, and log via tool_label(). The edit succeeded with lint ok, but Pyright flags cfg as unbound at line 520 because it is used in log.append before parse_config(lines) is called.

## Facts
- Modified /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py lines around 516-553
- Replaced single --tool N (T-index) handling with support for both --tool N (T-index) and --extruder E (slicer-style, T = E-1)
- Added error when both --tool and --extruder are passed simultaneously
- Added bounds check: sep_tool must be within [0, max(n_tools, 1)), else FillError listing tool_table(cfg)
- Log messages changed from 'T%d' raw formatting to tool_label(cfg, tool) for both main and separator extruder
- Uses getattr(opts, 'tool', None) and getattr(opts, 'extruder', None) instead of direct opts.tool access
- Lint status: ok; LSP diagnostic: ERROR [520:27] "cfg" is unbound [reportUnboundVariable] because cfg = parse_config(lines) runs after first log.append using cfg
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- CLI argument handling (--tool / --extruder)
- gcode-stacked-prints
- Python variable binding / reportUnboundVariable

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`

_Importance: 6 · Confidence: 1_
