---
type: Search
title: Located command dispatch functions in Hermes agent code
description: grep searches found line numbers for get_command_args and _dispatch_quick
resource: agentmemory://observation/obs_mu6wzos3_cb9d8895f72e
tags: ["command argument parsing", "command dispatch", "get_command_args", "_dispatch_quick", "search"]
timestamp: 2026-09-18T12:08:10.031574+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

Ran two grep commands to locate key command-handling functions in the Hermes agent codebase. Found get_command_args at line 102 of event.py and _dispatch_quick at line 491 of methods_tools.py, providing reference points for understanding command argument parsing and dispatch logic.

## Facts
- get_command_args method defined at line 102 in ~/.hermes/hermes-agent/gateway/platforms/event.py
- _dispatch_quick function defined at line 491 in ~/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Search executed via hermes_tools terminal with two grep commands, completed successfully

## Concepts
- command argument parsing
- command dispatch
- get_command_args
- _dispatch_quick

## Files
- `~/.hermes/hermes-agent/gateway/platforms/event.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
