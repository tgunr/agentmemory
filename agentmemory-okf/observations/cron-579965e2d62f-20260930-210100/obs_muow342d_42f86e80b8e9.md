---
type: Error
title: Tool call batching violation
description: Attempted to batch multiple local tool calls in a single invocation
resource: agentmemory://observation/obs_muow342d_42f86e80b8e9
tags: ["tool batching", "MCP", "batching constraints", "error"]
timestamp: 2026-10-01T02:02:41.360337+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260930_210100
importance: 3
confidence: 1
---
# Summary

The tool execution failed because the agent attempted to batch two local MCP tool calls together. To resolve this, the calls must be split into individual tool_call invocations.

## Facts
- The user attempted to call `mcp__iMCP__location_current` and `mcp__apple_mcp__calendar` in a single `tool_call` request.
- Local tools cannot be batched; only tools with `connectors__` prefixes allow batching.
- The system requires separate tool_call invocations for each local tool.

## Concepts
- tool batching
- MCP
- batching constraints

_Importance: 3 · Confidence: 1_
