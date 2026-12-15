---
type: CommandRun
title: Search for command state constants
description: Searching tui_gateway/methods_tools.py for pending and blocked command patterns
resource: agentmemory://observation/obs_mt4cip3f_46457c7fe602
tags: ["command state management", "worker blocking", "input pending", "commandrun"]
timestamp: 2026-08-22T12:19:50.280937+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

The user searched for specific identifiers used to track command states within the TUI gateway. This helps locate the logic that determines if a command is waiting for user input or if the worker is blocked.

## Facts
- Found line 1150: comment referencing _PENDING_INPUT_COMMANDS definition
- Found line 1165: check for _cmd_base in _PENDING_INPUT_COMMANDS
- Found line 1178: check for _cmd_base in _WORKER_BLOCKED_COMMANDS

## Concepts
- command state management
- worker blocking
- input pending

## Files
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
