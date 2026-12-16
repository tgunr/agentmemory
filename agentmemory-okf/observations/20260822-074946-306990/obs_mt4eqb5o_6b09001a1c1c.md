---
type: CommandRun
title: Test basic-memory MCP tool via Python subprocess
description: Attempting to write and read a note using the basic-memory binary
resource: agentmemory://observation/obs_mt4eqb5o_6b09001a1c1c
tags: ["MCP (Model Context Protocol)", "JSON-RPC", "asyncio.exceptions.CancelledError", "subprocess testing", "commandrun"]
timestamp: 2026-08-22T13:21:44.696814+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

The agent attempted to programmatically test the basic-memory MCP tool by wrapping JSON-RPC calls in a Python subprocess. Both the write and read attempts failed due to invalid request parameters, suggesting a mismatch in the expected schema or method invocation.

## Facts
- Command attempts to call 'write_note' and 'read_note' via the /Users/davec/.local/bin/basic-memory MCP server.
- Both write and read operations failed with JSON-RPC error code -32602 (Invalid request parameters).
- The stderr indicates an asyncio.exceptions.CancelledError occurred during execution.

## Concepts
- MCP (Model Context Protocol)
- JSON-RPC
- asyncio.exceptions.CancelledError
- subprocess testing

## Files
- `/Users/davec/.local/bin/basic-memory`

_Importance: 5 · Confidence: 1_
