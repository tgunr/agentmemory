---
type: Error
title: WebSocket Connection Failed: Invalid JSON-RPC Format
description: Testing optimize and classify command.dispatch via WebSocket
resource: agentmemory://observation/obs_mt4hjjbd_c03e0bc13924
tags: ["JSON-RPC 2.0", "WebSocket protocol", "aiohttp", "command.dispatch", "Parse error", "error"]
timestamp: 2026-08-22T14:40:27.525078+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 6
confidence: 1
---
# Summary

A Python test script using aiohttp failed while attempting to dispatch 'optimize' and 'classify' commands via WebSocket. The server rejected the initial connection or message with a JSON-RPC parse error, suggesting the protocol implementation or the message structure is incorrect.

## Facts
- The test script attempted to connect to a WebSocket server at http://127.0.0.1:55254
- The server returned a 400 Bad Request error
- The error payload indicates a JSON-RPC Parse error: "Invalid message format" (code -32700)
- aiohttp raised a BadHttpMessage exception because the server sent a JSON error response where an HTTP upgrade/protocol response was expected

## Concepts
- JSON-RPC 2.0
- WebSocket protocol
- aiohttp
- command.dispatch
- Parse error

## Files
- `None (inline script)`

_Importance: 6 · Confidence: 1_
