---
type: CommandRun
title: Investigate quick_commands and _load_cfg usage
description: Searching for quick_commands type handling and configuration loading patterns
resource: agentmemory://observation/obs_mt4i7bzu_1d2fc9ffbcdf
tags: ["configuration loading", "quick commands", "Python dict get pattern", "commandrun"]
timestamp: 2026-08-22T14:58:57.783795+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The user attempted to trace how 'slash' commands are handled within the quick_commands configuration. While the 'slash' pattern search yielded nothing, the command confirmed that `_load_cfg()` is the primary mechanism for loading the quick_commands dictionary in `methods_tools.py`.

## Facts
- grep for "slash" type handling in quick_commands returned no results in specified files.
- The method `_load_cfg()` is used in `tui_gateway/methods_tools.py` to retrieve "quick_commands", "moa", "display", and "goals" from configuration.
- `_load_cfg().get("quick_commands", {})` is used at lines 324 and 459 of `tui_gateway/methods_tools.py`.

## Concepts
- configuration loading
- quick commands
- Python dict get pattern

## Files
- `tui_gateway/methods_tools.py`
- `gateway/run.py`
- `cli.py`

_Importance: 3 · Confidence: 1_
