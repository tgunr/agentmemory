---
type: Error
title: MCP Client JSON-RPC Parsing Errors
description: Tail of errors.log and gui.log from hermes profile
resource: agentmemory://observation/obs_mt4i7buy_a952f5abbe3e
tags: ["JSON-RPC", "MCP (Model Context Protocol)", "stdio communication", "pydantic validation error", "parsing error", "error"]
timestamp: 2026-08-22T14:58:57.606864+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 7
confidence: 1
---
# Summary

The MCP client is encountering critical parsing errors because the underlying server is emitting non-JSON stdout/stderr messages (likely connection/port scanning logs) which the stdio client tries to interpret as JSON-RPC. This disrupts communication between the agent and the MCP server. Additionally, suspicious tool descriptions and token exchange degradation were noted.

## Facts
- mcp.client.stdio is failing to parse messages from the server via stdio
- pydantic_core._pydantic_core.ValidationError is raised because the server is sending plain text instead of valid JSON-RPC
- The problematic input strings include: "Will try ports: 3025...", "Checking 127.0.0.1:3025...", and "Successfully found server at 127.0.0.1:3025"
- Warnings identified regarding 'BetterTouchTool' MCP server tools ('run_javascript' and 'compile_swift_plugin') having suspicious description content
- Agent credential pool warning: Copilot token exchange degraded to RAW token

## Concepts
- JSON-RPC
- MCP (Model Context Protocol)
- stdio communication
- pydantic validation error
- parsing error

## Files
- `~/.hermes/profiles/develop/logs/errors.log`
- `~/.hermes/profiles/develop/logs/gui.log`

_Importance: 7 · Confidence: 1_
