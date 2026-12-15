---
type: Error
title: Batching error in tool_call
description: Attempted multiple local tool calls in a single request
resource: agentmemory://observation/obs_mumm51hj_68bc3890a77e
tags: ["tool batching", "MCP tool call", "batching constraints", "error"]
timestamp: 2026-09-29T11:48:42.821479+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260929_064817
importance: 3
confidence: 1
---
# Summary

The tool execution failed because the request contained two local MCP tool calls in a single batch. The system requires local tools to be invoked individually, whereas only 'connectors__' prefixed tools support batching.

## Facts
- The user attempted to call both 'mcp__apple_mcp__calendar' and 'mcp__iMCP__calendars_list' in one tool_call invocation.
- Local tools cannot be batched together; only connector-prefixed tools can be batched.
- The error message specifies that each local tool must be sent as a separate tool_call invocation.

## Concepts
- tool batching
- MCP tool call
- batching constraints

_Importance: 3 · Confidence: 1_
