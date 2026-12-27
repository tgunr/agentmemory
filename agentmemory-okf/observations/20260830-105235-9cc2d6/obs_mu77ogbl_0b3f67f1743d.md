---
type: Search
title: command.dispatch and slash.exec references across tui_gateway
description: Search results for slash.exec|command.dispatch|_dispatch_quick|skill command in .py files
resource: agentmemory://observation/obs_mu77ogbl_0b3f67f1743d
tags: ["command dispatch", "slash.exec", "RPC method registration", "skill commands", "command.dispatch pipeline", "search"]
timestamp: 2026-09-18T17:07:21.626266+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A pattern search across the tui_gateway package located the command dispatch architecture: method contracts are declared in contracts/tools_commands.py, implementations live in methods_tools.py with a multi-stage dispatch pipeline, and slash.exec in methods_slash.py routes certain built-in and skill commands to command.dispatch. server.py treats both methods as blocking RPC endpoints. This establishes how /goal, /loop, skill commands, and slash commands flow through the system.

## Facts
- 32 total matches found across 6 Python files in /Users/davec/.hermes/hermes-agent/tui_gateway
- contracts/tools_commands.py line 276 registers method("command.dispatch"); line 301 registers method("slash.exec")
- methods_tools.py line 493 defines _dispatch_quick; line 846 decorates @method("command.dispatch"); line 866 decorates @method("slash.exec")
- command.dispatch pipeline stages: _dispatch_quick, _dispatch_plugin, _dispatch_bundle, _dispatch_skill, _SLASH_BUILTINS.get(name)
- slash.exec runs on the RPC pool, not inside a turn; routes pending-input built-ins and skill commands to command.dispatch
- server.py lines 173-174 list "slash.exec" and "command.dispatch" among blocking RPC methods
- methods_session_control.py line 326 retrieves handler via _methods.get("command.dispatch"); line 328 returns 5031 if unavailable

## Concepts
- command dispatch
- slash.exec
- RPC method registration
- skill commands
- command.dispatch pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session_control.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/tools_commands.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
