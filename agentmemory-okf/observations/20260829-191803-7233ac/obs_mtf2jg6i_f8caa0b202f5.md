---
type: FileRead
title: Read ws.py WebSocket message loop (lines 455-514)
description: JSON-RPC dispatch, heartbeat, and error handling in TUI gateway
resource: agentmemory://observation/obs_mtf2jg6i_f8caa0b202f5
tags: ["JSON-RPC", "WebSocket gateway", "asyncio thread dispatch", "heartbeat ping", "fileread"]
timestamp: 2026-08-30T00:25:57.157765+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

Inspected the WebSocket message-processing loop in the TUI gateway. It parses JSON-RPC requests, replies to parse errors and heartbeats inline, dispatches other methods on a thread pool, and converts dispatch crashes into -32603 internal-error responses. Failed sends increment counters and terminate the connection.

## Facts
- File /Users/davec/.hermes/hermes-agent/tui_gateway/ws.py, lines 455-514 of 596 total
- Handles parse errors with JSON-RPC code -32700 and sends parse-error reply via transport.write_async
- Handles "gateway.ping" method by returning {"ok": True} result as heartbeat reply
- Dispatches other requests via await asyncio.to_thread(server.dispatch, req, transport)
- Catches dispatch exceptions, increments dispatch_crashes, returns -32603 internal error reply
- Tracks send_failures and disconnect_reason on failed transport writes; breaks loop on failure

## Concepts
- JSON-RPC
- WebSocket gateway
- asyncio thread dispatch
- heartbeat ping

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/ws.py`

_Importance: 4 · Confidence: 1_
