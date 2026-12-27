---
type: CommandRun
title: Found command.dispatch handler registration
description: grep located @method decorator for command.dispatch in methods_tools.py
resource: agentmemory://observation/obs_mt39mvbw_bd78aa0fb04f
tags: ["command dispatch handler", "method decorator registration", "TUI gateway method routing", "commandrun"]
timestamp: 2026-08-21T18:11:19.959263+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 0.9
---
# Summary

A terminal grep command searched for the command.dispatch handler registration and found it at line 445 of methods_tools.py, marked with the @method("command.dispatch") decorator. This identifies where the command dispatch endpoint is registered in the TUI gateway's method routing.

## Facts
- Line 445 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py contains "@method(\"command.dispatch\")"
- grep exit code was 0, confirming the pattern matched successfully

## Concepts
- command dispatch handler
- method decorator registration
- TUI gateway method routing

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 0.9_
