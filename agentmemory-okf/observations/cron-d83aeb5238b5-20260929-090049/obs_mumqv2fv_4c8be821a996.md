---
type: Error
title: Batch tool call failure
description: Attempted to call multiple local MCP tools in a single batch
resource: agentmemory://observation/obs_mumqv2fv_4c8be821a996
tags: ["tool batching", "MCP (Model Context Protocol)", "atomic tool calls", "error"]
timestamp: 2026-09-29T14:00:55.576703+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_090049
importance: 3
confidence: 1
---
# Summary

The execution failed because the agent tried to batch two local MCP tool calls. The error specifies that local tools must be invoked individually, while only connector-type tools support batching.

## Facts
- The user attempted to call `mcp__iMCP__calendars_list` and `mcp__iMCP__reminders_lists` simultaneously.
- The tool engine returned an error stating that local tools cannot be batched.
- Only tools with the `connectors__` prefix are allowed to be batched together.

## Concepts
- tool batching
- MCP (Model Context Protocol)
- atomic tool calls

_Importance: 3 · Confidence: 1_
