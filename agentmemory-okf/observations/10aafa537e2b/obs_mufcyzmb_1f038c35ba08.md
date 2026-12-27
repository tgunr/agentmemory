---
type: FileRead
title: Read console WebSocket router implementation
description: /Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py lines 150-230
resource: agentmemory://observation/obs_mufcyzmb_1f038c35ba08
tags: ["WebSocket console engine", "async worker cancellation and timeout", "JSON frame protocol", "控制台引擎", "fileread"]
timestamp: 2026-09-24T09:57:40.687012+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read a section of chat_ws.py containing the curated console engine implementation. The code defines console command execution with scoped profiling/interrupt handling, cooperative worker unwinding on cancel/timeout, and a _ConsoleSender class that serializes JSON WebSocket frames (output, error, complete) with a fixed prompt suffix. This reveals the architecture for the dashboard's in-process console feature.

## Facts
- File implements an in-process console engine at /api/console exchanging JSON frames with a dashboard xterm overlay via WebSocket
- Console constants: _CONSOLE_PROMPT="hermes> ", command timeout 60s, unwind timeout 10s, output limit 50000
- _execute_console_line runs engine.execute(line, confirmed=confirmed) inside _profile_scope and bind_interrupt_scope
- _unwind_console_worker cooperatively cancels console workers on cancel/timeout, waiting up to _CONSOLE_UNWIND_TIMEOUT_SECONDS for thread exit
- _ConsoleSender serializes frames onto one WebSocket socket with an asyncio.Lock, owning the prompt suffix
- _ConsoleSender methods include send, prompt, error, complete, error_then_complete, and send_result with typed JSON frames

## Concepts
- WebSocket console engine
- async worker cancellation and timeout
- JSON frame protocol
- 控制台引擎

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py`

_Importance: 4 · Confidence: 1_
