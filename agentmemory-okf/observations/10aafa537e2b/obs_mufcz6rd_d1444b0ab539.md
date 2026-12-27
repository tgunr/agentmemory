---
type: FileRead
title: Read chat_ws.py WebSocket command execution logic
description: Lines 300-379 of hermes_cli/web_routers/chat_ws.py
resource: agentmemory://observation/obs_mufcz6rd_d1444b0ab539
tags: ["asyncio task management", "WebSocket command handler", "command generation staleness prevention", "fileread"]
timestamp: 2026-09-24T09:57:49.941632+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read lines 300-379 of chat_ws.py, revealing the WebSocket console command execution layer. The code manages console command lifecycle via command_generation to prevent stale results, supports timeouts and cancellations with proper cleanup, and processes incoming WebSocket frames including ping and cancel.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py
- State tracked: active_task, pending_confirmation, command_generation
- run_command uses asyncio.wait_for with _CONSOLE_COMMAND_TIMEOUT_SECONDS timeout
- Timeout and exception handlers clear pending_confirmation when command_id matches command_generation
- start_command increments command_generation and creates an asyncio task for run_command
- Cancel frame increments command_generation, cancels active_task, then awaits it with CancelledError suppression
- WebSocket receive loop handles ping, cancel, and disconnect message types

## Concepts
- asyncio task management
- WebSocket command handler
- command generation staleness prevention

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py`

_Importance: 4 · Confidence: 1_
