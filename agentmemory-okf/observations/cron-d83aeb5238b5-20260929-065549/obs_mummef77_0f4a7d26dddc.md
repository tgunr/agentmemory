---
type: Error
title: Batch tool call error
description: Attempted to call calendar and reminders tools in a single batch
resource: agentmemory://observation/obs_mummef77_0f4a7d26dddc
tags: ["tool batching", "MCP (Model Context Protocol)", "API constraints", "error"]
timestamp: 2026-09-29T11:56:00.493568+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260929_065549
importance: 3
confidence: 1
---
# Summary

The agent attempted to batch multiple local MCP tool calls into a single request. The system rejected this, specifying that only connector-type tools support batching and requiring individual calls for the calendar and reminders tools.

## Facts
- The tool_call mechanism only allows batching for tools with 'connectors__' prefixes.
- The request failed because it contained two local tool calls: mcp__apple_mcp__calendar and mcp__apple_mcp__reminders.
- Error requires splitting the requests into separate tool_call invocations.

## Concepts
- tool batching
- MCP (Model Context Protocol)
- API constraints

_Importance: 3 · Confidence: 1_
