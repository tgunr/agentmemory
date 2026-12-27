---
type: CommandRun
title: command.dispatch method registration and routing discovered
description: grep found references in methods_tools.py
resource: agentmemory://observation/obs_mt3dziyc_1ba83eb34ed7
tags: ["command dispatch", "method routing", "_methods dictionary", "TUI gateway", "commandrun"]
timestamp: 2026-08-21T20:13:08.913121+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

A grep command searched methods_tools.py for references to command.dispatch and found five matches across lines 17, 445, 1166, 1169, and 1184. The method is registered via decorator at line 445 and invoked directly through the _methods dictionary at line 1169, indicating it serves as a central routing/dispatch mechanism for command execution in the TUI gateway.

## Facts
- @method("command.dispatch") decorator at line 445 in methods_tools.py
- _methods["command.dispatch"] invoked at line 1169 for direct routing
- Comment at line 17 mentions command.dispatch and _handle_message quick_commands exec paths
- Comment at line 1184 references command.dispatch for /snapshot restore
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py

## Concepts
- command dispatch
- method routing
- _methods dictionary
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
