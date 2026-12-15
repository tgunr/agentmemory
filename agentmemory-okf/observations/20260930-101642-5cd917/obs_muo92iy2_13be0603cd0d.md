---
type: Error
title: Invalid tool_call invocation
description: Tool call failed due to missing required parameters
resource: agentmemory://observation/obs_muo92iy2_13be0603cd0d
tags: ["tool calling", "schema validation", "API error handling", "error"]
timestamp: 2026-09-30T15:18:22.825092+00:00
source: agentmemory
session_id: 20260930_101642_5cd917
importance: 2
confidence: 1
---
# Summary

The agent attempted to use the tool_call tool without providing any tool executions. This resulted in a schema validation error indicating that the mandatory 'calls' array was missing.

## Facts
- The tool_call function was invoked with an empty input object
- The error message specifies that the 'calls' parameter is required
- 'calls' must be an array of objects containing 'name' and 'arguments'

## Concepts
- tool calling
- schema validation
- API error handling

_Importance: 2 · Confidence: 1_
