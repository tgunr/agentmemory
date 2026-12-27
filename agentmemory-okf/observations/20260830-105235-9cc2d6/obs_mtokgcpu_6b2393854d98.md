---
type: Search
title: Searched for subprocess/exec and slash command dispatch patterns
description: grep across tui_gateway and hermes_cli for slash.exec, command.dispatch, subprocess.run, shell=True
resource: agentmemory://observation/obs_mtokgcpu_6b2393854d98
tags: ["subprocess command execution", "slash command dispatch", "shell=True injection surface", "search"]
timestamp: 2026-09-05T15:57:21.365625+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the hermes-agent codebase for slash command execution and subprocess usage patterns. It identified multiple files using subprocess.run with and without shell=True, concentrated in methods_tools.py, plus slash.exec/command.dispatch references in methods_slash.py, providing a map of where command execution and dispatch logic lives.

## Facts
- methods_slash.py line 1: slash.exec helpers docstring; line 232 references command.dispatch
- subprocess.run found in methods_bot_relay.py:34, methods_complete_helpers.py:30/34, methods_prompt.py:806, methods_tools.py:157/163/170/175/498, main_desktop.py:613/722
- shell=True appears in methods_tools.py:498 and methods_tools.py:1404
- _cli_exec_blocked defined at server.py:3175
- Execution-related functions in methods_groups.py:128 (_profile_execution_policy), :159 (_local_catalog)

## Concepts
- subprocess command execution
- slash command dispatch
- shell=True injection surface

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_bot_relay.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_groups.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete_helpers.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_desktop.py`

_Importance: 5 · Confidence: 1_
