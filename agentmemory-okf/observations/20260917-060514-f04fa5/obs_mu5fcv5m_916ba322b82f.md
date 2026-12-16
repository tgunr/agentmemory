---
type: Error
title: Tool call batching error
description: Session search failed due to multiple tool calls in a single request
resource: agentmemory://observation/obs_mu5fcv5m_916ba322b82f
tags: ["batch execution error", "tool call limitations", "parallel tool calls", "error"]
timestamp: 2026-09-17T11:06:45.558436+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 3
confidence: 0.9
---
# Summary

The agent tried to perform parallel searches to find information about multiplexing single profiles. This resulted in an error because the local environment does not support mixed or multi-local tool call batches.

## Facts
- The agent attempted to execute three simultaneous session_search calls: "multiplex single profile", "multiplex", and "single profile".
- The local tool execution engine failed because it requires exactly one entry per tool_call.

## Concepts
- batch execution error
- tool call limitations
- parallel tool calls

_Importance: 3 · Confidence: 0.9_
