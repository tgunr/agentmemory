---
type: FileRead
title: Read _substitute_quick_command_args and system.battery method
description: tui_gateway/methods_tools.py lines 14-38
resource: agentmemory://observation/obs_mt4j2nxg_c5fbfddf663f
tags: ["shell argument substitution", "shlex.quote", "TUI gateway method registration", "fileread"]
timestamp: 2026-08-22T15:23:19.585924+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Read a fragment of methods_tools.py showing the _substitute_quick_command_args helper, which safely substitutes shell command argument placeholders using shlex.quote(), handling quoted forms first to prevent nested quoting problems. Also observed the beginning of a system.battery method handler for the TUI status bar. The file is large and only a portion was captured.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Function _substitute_quick_command_args replaces $1/$@ placeholders with shlex.quote() output
- Quoted forms "$1", "$@", '$1', '$@' are replaced before bare $1/$@ to avoid nested-quote issues
- Returns cmd unchanged if arg is empty
- @method("system.battery") decorated function starts at line 33 for TUI status-bar battery read-out
- File is 2599 lines, 101755 bytes; only lines 14-38 shown in this read

## Concepts
- shell argument substitution
- shlex.quote
- TUI gateway method registration

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
