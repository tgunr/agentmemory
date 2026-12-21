---
type: CommandRun
title: Read slash.exec command routing logic in methods_tools.py
description: Lines 1139-1175 of tui_gateway/methods_tools.py in hermes-agent
resource: agentmemory://observation/obs_mt4dzrn7_9e91c78eabaf
tags: ["slash command routing", "command.dispatch", "_PENDING_INPUT_COMMANDS", "TUI gateway", "hermes-agent", "commandrun"]
timestamp: 2026-08-22T13:01:06.351120+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

The agent read a section of methods_tools.py showing how slash commands are dispatched in the Hermes TUI gateway. The code routes pending-input commands directly to command.dispatch, checks for live output first, and separates skill/bundle/plugin command handling from the slash worker to prevent TUI client fallback failures. This reveals the command routing architecture that determines whether a slash command executes immediately or gets queued for user input.

## Facts
- Command: sed -n '1139,1175p' tui_gateway/methods_tools.py, exit code 0
- The slash.exec method handles slash commands by extracting base command and argument after stripping leading '/'
- Live slash command output is checked first via _live_slash_command_output with session_id, session, _cmd_base, and _cmd_arg
- Commands in _PENDING_INPUT_COMMANDS are routed directly to command.dispatch to avoid frontend retry failures
- Skill, bundle, and _pending_input commands must NOT go through the slash worker
- Plugin commands avoid the worker but still return normal slash.exec output to keep the TUI pager path
- Empty command returns error 4004 with message "empty command"

## Concepts
- slash command routing
- command.dispatch
- _PENDING_INPUT_COMMANDS
- TUI gateway
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
