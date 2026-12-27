---
type: CommandRun
title: Gateway error log shows repeated JSONRPC parse failures
description: Inspected /Users/davec/.hermes/logs/gateway.error.log for exceptions
resource: agentmemory://observation/obs_mtfaol1p_2561b71c1a4b
tags: ["JSONRPC message parsing", "MCP stdio client", "pydantic validation error", "gateway error log", "commandrun"]
timestamp: 2026-08-30T04:13:53.675150+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A terminal command tailed the Hermes gateway error log and surfaced repeated JSONRPC validation failures. The MCP stdio client cannot parse messages from the server because it receives invalid/empty JSON, producing pydantic ValidationErrors on the JSONRPC message union type. This indicates a server-side output problem rather than a client schema issue.

## Facts
- Log contains repeated pydantic_core.ValidationError for union[JSONRPCRequest,JSONRPCNotification,JSONRPCResponse,JSONRPCError]
- ERROR mcp.client.stdio: Failed to parse JSONRPC message from server, occurring multiple times around 2026-08-29 19:34:12
- Traceback originates in mcp/client/stdio.py line 221, _parse_line, calling types.jsonrpc_message_adapter.validate_json
- Underlying error: Invalid JSON: expected value at line 1 column 1 [type=json_invalid], indicating empty or malformed server output
- Python environment: /Users/davec/.hermes/hermes-agent/.venv/lib/python3.11/site-packages/

## Concepts
- JSONRPC message parsing
- MCP stdio client
- pydantic validation error
- gateway error log

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent/.venv/lib/python3.11/site-packages/mcp/client/stdio.py`

_Importance: 5 · Confidence: 1_
