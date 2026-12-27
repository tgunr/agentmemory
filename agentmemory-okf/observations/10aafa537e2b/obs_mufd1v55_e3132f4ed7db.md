---
type: Search
title: shell.exec method locations in tui_gateway
description: Search for "shell.exec" across Python files in tui_gateway/
resource: agentmemory://observation/obs_mufd1v55_e3132f4ed7db
tags: ["shell.exec", "RPC method registration", "approval safety module", "search"]
timestamp: 2026-09-24T09:59:54.854852+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Located all three integration points of the shell.exec RPC method: registration in server.py, contract definition in tools_commands.py, and handler implementation in methods_tools.py. The handler has a guard that fails with error 5001 if the approval safety module cannot be imported.

## Facts
- tui_gateway/server.py:174 registers "shell.exec" among available methods
- tui_gateway/contracts/tools_commands.py:152-166 defines shell.exec method signature with ShellExecParams and ShellExecResult
- tui_gateway/methods_tools.py:1730 decorates the handler with @method("shell.exec")
- tui_gateway/methods_tools.py:1744 returns error 5001 when approval safety module is not importable

## Concepts
- shell.exec
- RPC method registration
- approval safety module

## Files
- `tui_gateway/server.py`
- `tui_gateway/contracts/tools_commands.py`
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
