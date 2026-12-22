---
type: FileRead
title: Read methods_tools.py JSON-RPC handlers
description: tui_gateway module, first 25 of 2599 lines
resource: agentmemory://observation/obs_mt4gstsw_e9dcd2431da0
tags: ["JSON-RPC handlers", "HandlerRegistry", "shell argument substitution", "code splitting / module refactoring", "fileread"]
timestamp: 2026-08-22T14:19:41.406002+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 4
confidence: 1
---
# Summary

Read the first 25 lines of methods_tools.py, which houses JSON-RPC handlers split out from server.py. The file is large (2599 lines) and handlers are preserved byte-identical, rebound at install time. The visible portion shows a shell argument substitution helper using shlex.quote to avoid nested quoting issues.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 101755 bytes, total lines: 2599, truncated at line 25
- Contains JSON-RPC handlers for slash.exec, insights, rollback, browser-plugins-cron-skills moved verbatim from server.py
- Handler bodies are byte-identical to pre-split server.py form, rebound onto server.py globals at install time via method_ctx.py
- Uses HandlerRegistry from .method_ctx; exposes method and profile_scoped decorators
- Contains _substitute_quick_command_args(cmd, arg) function for replacing $1/$@ with shell-quoted args using shlex.quote()

## Concepts
- JSON-RPC handlers
- HandlerRegistry
- shell argument substitution
- code splitting / module refactoring

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
