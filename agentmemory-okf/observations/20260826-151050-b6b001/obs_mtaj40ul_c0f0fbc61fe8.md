---
type: Error
title: Failed memory profile request
description: Tool call error due to missing required arguments
resource: agentmemory://observation/obs_mtaj40ul_c0f0fbc61fe8
tags: ["tool call error", "parameter validation", "memory profiling", "error"]
timestamp: 2026-08-26T20:11:00.042834+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 2
confidence: 1
---
# Summary

The attempt to generate a memory profile failed because the 'project' parameter was not provided in the tool call. The agent needs to retry with the correct project path to proceed with memory analysis.

## Facts
- Tool 'mcp__agentmemory__memory_profile' requires a 'project' argument
- The 'project' argument must be a string representing the project path
- Optional 'refresh' argument is supported as a string

## Concepts
- tool call error
- parameter validation
- memory profiling

_Importance: 2 · Confidence: 1_
