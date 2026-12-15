---
type: Error
title: Batch tool call error
description: Attempted multiple local tool calls in a single invocation
resource: agentmemory://observation/obs_muulsct9_ed3199b24ba4
tags: ["tool batching constraints", "MCP tool invocation", "error"]
timestamp: 2026-10-05T02:01:00.378838+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261004_210009
importance: 3
confidence: 1
---
# Summary

A tool call failed because it attempted to execute two local MCP tools simultaneously. The system requires local tool calls to be issued individually rather than batched.

## Facts
- The user attempted to batch `mcp__iMCP__calendars_list` and `mcp__iMCP__location_current`.
- Local tools cannot be batched; only tools with `connectors__` prefixes are allowed in batches.
- Error requires splitting the calls into separate `tool_call` invocations.

## Concepts
- tool batching constraints
- MCP tool invocation

_Importance: 3 · Confidence: 1_
