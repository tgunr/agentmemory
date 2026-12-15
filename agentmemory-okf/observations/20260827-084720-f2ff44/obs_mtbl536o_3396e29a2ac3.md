---
type: Search
title: Search connection logic in run.py
description: Searching for platform connection and timeout patterns
resource: agentmemory://observation/obs_mtbl536o_3396e29a2ac3
tags: ["asyncio timeout patterns", "detach-on-timeout pattern", "connection retry logic", "platform adapter connection", "search"]
timestamp: 2026-08-27T13:55:35.132682+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 7
confidence: 1
---
# Summary

The search identified critical connection management logic in `run.py`. Specifically, it revealed how the gateway handles platform connections defensively using timeouts and custom task management to avoid blocking the entire system during adapter failures or long connection attempts.

## Facts
- Found connection logic in /Users/davec/.hermes/hermes-agent/gateway/run.py
- The `_connect_adapter_with_timeout` method handles platform connections with a timeout mechanism.
- Uses a "detach-on-timeout" pattern with `asyncio.ensure_future` and `asyncio.wait` instead of `asyncio.wait_for` to prevent blocked recovery if an adapter catches `CancelledError`.
- `is_reconnect` flag is passed to `adapter.connect()` to distinguish between cold starts and watcher reconnects (ref #46621).
- Supports a cold-start budget for platforms with long connection times (ref #85993).

## Concepts
- asyncio timeout patterns
- detach-on-timeout pattern
- connection retry logic
- platform adapter connection

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 7 · Confidence: 1_
