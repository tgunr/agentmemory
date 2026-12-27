---
type: FileRead
title: Read slash.exec handler in methods_tools.py
description: lines 1132-1171 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt39xnb0_f487342b9ba6
tags: ["slash command execution handler", "_PENDING_INPUT_COMMANDS routing", "TUI gateway method dispatch", "fileread"]
timestamp: 2026-08-21T18:19:42.776841+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read lines 1132-1171 of methods_tools.py showing the slash.exec method handler. The handler strips the leading slash, checks for live output via _live_slash_command_output, and routes _PENDING_INPUT_COMMANDS directly to command.dispatch instead of returning an error that requires frontend retry. Skill/bundle/pending-input commands bypass the slash worker, while plugin commands avoid the worker but still return normal slash.exec output for TUI pager compatibility.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 101056 bytes, 2588 total lines
- Read offset 1132, limit 40 lines; output truncated at line 1171
- @method("slash.exec") handler parses and executes slash commands
- Skill, bundle, and _pending_input commands must NOT go through the slash worker
- Plugin commands avoid the worker but still return normal slash.exec output so TUI keeps pager path
- _live_slash_command_output is called first; returns directly if not None
- Commands in _PENDING_INPUT_COMMANDS route directly to command.dispatch to avoid frontend retry failures
- Error codes referenced: 5009 (compress failed), 4018 (not quick/plugin/bundle/skill command), 4004 (empty command)

## Concepts
- slash command execution handler
- _PENDING_INPUT_COMMANDS routing
- TUI gateway method dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
