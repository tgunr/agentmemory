---
type: Error
title: MCP Memory Tool Timeout
description: mcp__basic_memory__list_memory_projects failed
resource: agentmemory://observation/obs_mtaj40uz_6ccc50e416b2
tags: ["MCP stdio subprocess", "TimeoutError", "basic-memory", "error"]
timestamp: 2026-08-26T20:11:00.057449+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 0.9
---
# Summary

An attempt to list memory projects failed because the underlying MCP stdio subprocess for 'basic-memory' had already exited. This indicates a crash or termination of the memory management service.

## Facts
- The 'basic-memory' MCP stdio subprocess exited unexpectedly.
- The call failed with a TimeoutError before reaching the 300s limit.

## Concepts
- MCP stdio subprocess
- TimeoutError
- basic-memory

_Importance: 5 · Confidence: 0.9_
