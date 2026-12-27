---
type: CommandRun
title: Viewed command.dispatch and slash.exec RPC handlers
description: sed lines 840-890 of methods_tools.py
resource: agentmemory://observation/obs_mtokkwf1_db863659588f
tags: ["RPC method dispatch", "command routing stages", "slash command worker", "double-checked locking", "command.dispatch", "slash.exec", "commandrun"]
timestamp: 2026-09-05T16:00:53.528266+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Read lines 840-890 of methods_tools.py showing two RPC methods: command.dispatch uses a load-bearing stage order (quick > plugin > bundle > skill > built-in) to resolve commands, while slash.exec routes slash commands through live output, pending-input bundles, plugin handlers, or a lazily-spawned slash worker with thread-safe first-use spawn. This reveals how the TUI gateway distinguishes between interactive slash commands and programmatic command dispatch.

## Facts
- File path: ~/.hermes/hermes-agent/tui_gateway/methods_tools.py
- command.dispatch routes through ordered stages: quick, plugin, bundle, skill, then _SLASH_BUILTINS
- slash.exec blocks skill/bundle/_PENDING_INPUT_COMMANDS from reaching the slash worker
- slash_exec double-checks _slash_spawn_lock under _sessions_lock to prevent leaked MCP-fleet workers
- snapshot restore commands are blocked in slash.exec and redirected to command.dispatch

## Concepts
- RPC method dispatch
- command routing stages
- slash command worker
- double-checked locking
- command.dispatch
- slash.exec

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
