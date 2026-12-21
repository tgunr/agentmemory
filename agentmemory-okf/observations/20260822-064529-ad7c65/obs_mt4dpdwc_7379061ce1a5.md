---
type: CommandRun
title: Grep slash.exec and command.dispatch in methods_tools.py
description: Searched TUI gateway tools file for command routing patterns
resource: agentmemory://observation/obs_mt4dpdwc_7379061ce1a5
tags: ["command routing", "JSON-RPC method dispatch", "slash.exec", "command.dispatch", "quick commands", "commandrun"]
timestamp: 2026-08-22T12:53:01.977072+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Searched the TUI gateway methods_tools.py file for command dispatch and slash exec patterns to understand how commands are routed. Found that slash.exec delegates to command.dispatch for specific command types, and quick commands are resolved from config with argument substitution. This reveals the command routing architecture between slash commands and the command.dispatch JSON-RPC method.

## Facts
- Command: grep -rn "slash.exec\|command.dispatch\|process_command\|quick_command" tui_gateway/methods_tools.py | head -20
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- @method("command.dispatch") defined at line 445
- @method("slash.exec") defined at line 1139
- slash.exec routes certain commands directly to command.dispatch (lines 1166, 1197)
- _substitute_quick_command_args helper at line 14 used by quick_commands exec paths
- Quick commands loaded from config at lines 318, 453
- Exit code 0, no errors

## Concepts
- command routing
- JSON-RPC method dispatch
- slash.exec
- command.dispatch
- quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
