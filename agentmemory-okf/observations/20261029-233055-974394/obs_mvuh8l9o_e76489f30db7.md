---
type: FileRead
title: Read start of tui_gateway/methods_session.py
description: Inspected first 46 lines of session/delegation/spawn-tree/billing/pet handlers module
resource: agentmemory://observation/obs_mvuh8l9o_e76489f30db7
tags: ["Python decorators", "JSON-RPC handlers", "session resolution", "database context manager", "fileread"]
timestamp: 2026-10-30T04:33:22.089092+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

The first 46 lines establish the shared plumbing for session-related JSON-RPC handlers. It shows how session resolution and optional database contexts are wrapped around handler functions, with live versus non-live session variants.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py
- Command used: sed -n 1,46p
- Module defines HandlerRegistry/method/_profile_scoped bindings via method_ctx
- Defines _session_arg, _with_session, _with_live_session, _session_method, and _with_db decorators/helpers
- _session_method defaults to non-live session resolution; live=True waits for agent build
- _with_db appends a database context, either session-scoped or profile-scoped, returning db unavailable error when None

## Concepts
- Python decorators
- JSON-RPC handlers
- session resolution
- database context manager

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`

_Importance: 2 · Confidence: 1_
