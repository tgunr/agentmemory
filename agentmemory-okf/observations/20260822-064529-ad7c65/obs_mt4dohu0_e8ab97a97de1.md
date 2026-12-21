---
type: CommandRun
title: MCP stdio JSON-RPC parse errors in gateway log
description: Gateway error log shows an MCP server printing plain-text probe lines instead of JSON-RPC, plus keepalive failures
resource: agentmemory://observation/obs_mt4dohu0_e8ab97a97de1
tags: ["MCP stdio transport", "JSON-RPC message parsing", "pydantic ValidationError", "MCP keepalive and reconnect", "ClosedResourceError", "log inspection", "commandrun"]
timestamp: 2026-08-22T12:52:20.420218+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

Inspected the tail of the gateway error log after a cluster of MCP keepalive failures. The root cause appears to be an MCP stdio server writing human-readable probe/progress text to stdout instead of JSON-RPC frames, which the client's pydantic JSONRPCMessage parser rejects. The comfyui, docmost, and zen servers then went degraded on closed resources, so this points to a transport/logging bug rather than a network problem.

## Facts
- Tail of /Users/davec/.hermes/logs/gateway.error.log revealed tracebacks timestamped 2026-08-22 07:14:56
- Failure occurs in mcp/client/stdio/__init__.py line 155, stdout_reader, calling JSONRPCMessage.model_validate_json on each stdout line
- Pydantic ValidationError: Invalid JSON at line 1 column 1 because the MCP server emitted plain text: 'Will try ports: 3025, 3032, 3033, 3034, 3035', 'Checking 127.0.0.1:3025...', and 'Successfully found server at 127.0.0.1:3025'
- Repeated ERROR mcp.client.stdio: Failed to parse JSONRPC message from server for each of those plain-text lines
- Keepalive failures triggered reconnects (state connected to degraded) with ClosedResourceError for MCP servers 'comfyui', 'docmost', and 'zen' at 07:14:57
- Log was truncated by head -80 at an ERROR gateway.platforms.bluebu... entry, possibly the BlueBubbles platform

## Concepts
- MCP stdio transport
- JSON-RPC message parsing
- pydantic ValidationError
- MCP keepalive and reconnect
- ClosedResourceError
- log inspection

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent/.venv/lib/python3.11/site-packages/mcp/client/stdio/__init__.py`

_Importance: 6 · Confidence: 1_
