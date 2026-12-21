---
type: discovery
title: Gateway on port 55254 rejects command.dispatch as unknown method
description: Raw TCP JSON-RPC probe of local gateway returns -32601 Method not found
resource: agentmemory://observation/obs_mt4hk6to_fdb0afa746e4
tags: ["JSON-RPC 2.0", "raw TCP socket RPC", "gateway port 55254", "method not found -32601", "command dispatch protocol", "discovery"]
timestamp: 2026-08-22T14:40:57.991862+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A python socket script confirmed the gateway on port 55254 speaks newline-delimited JSON-RPC over raw TCP and correctly echoes request ids, but the assumed method name 'command.dispatch' does not exist. Both the optimize and classify attempts failed with -32601 Method not found, so the correct RPC method name (or an introspection/method-listing call) must be determined before dispatching commands.

## Facts
- Local gateway at 127.0.0.1:55254 accepts raw JSON-RPC 2.0 over plain TCP, no WebSocket handshake needed
- Requests sent newline-delimited JSON (json.dumps(...) + '\n') on a socket with 15s timeout
- Method 'command.dispatch' with params {name: 'optimize', arg: '...'} returns JSON-RPC error code -32601, message 'Method not found: Unknown method: command.dispatch'
- Same -32601 error returned for params {name: 'classify', arg: '...'}
- Responses echo matching ids ('test-opt', 'test-cls') and jsonrpc '2.0', confirming request framing/parsing works
- Script exited 0 with no stderr errors

## Concepts
- JSON-RPC 2.0
- raw TCP socket RPC
- gateway port 55254
- method not found -32601
- command dispatch protocol

_Importance: 5 · Confidence: 1_
