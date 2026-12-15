---
type: Error
title: Batch tool call violation
description: Attempted to batch multiple local MCP tools in a single call
resource: agentmemory://observation/obs_mumopxon_8008ea6d840c
tags: ["tool batching constraints", "MCP tool invocation", "error"]
timestamp: 2026-09-29T13:00:56.902277+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_080050
importance: 3
confidence: 1
---
# Summary

The tool call failed because it attempted to batch two local iMCP tool calls. The engine requires local tools to be executed sequentially rather than in a single batch request.

## Facts
- The agent attempted to call 'mcp__iMCP__calendars_list' and 'mcp__iMCP__events_fetch' simultaneously.
- Local tools (non-connector tools) cannot be batched in a single tool_call invocation.
- Only tools with 'connectors__' prefixes allow batching.

## Concepts
- tool batching constraints
- MCP tool invocation

_Importance: 3 · Confidence: 1_
