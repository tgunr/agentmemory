---
type: Error
title: Tool call error: missing 'calls' parameter
description: Attempted to initiate a tool call with invalid schema
resource: agentmemory://observation/obs_muo3ydgi_594c5b78ce5d
tags: ["tool schema validation", "API error handling", "Kanban integration", "error"]
timestamp: 2026-09-30T12:55:11.008886+00:00
source: agentmemory
session_id: 20260930_075331_99423b
importance: 3
confidence: 1
---
# Summary

An attempt was made to trigger a tool call to initialize a task, but the request failed because it lacked the required 'calls' array. This indicates a mismatch between the provided input and the expected tool schema.

## Facts
- The tool 'tool_call' was invoked with an incorrect payload structure.
- The error message specifies that the 'calls' array (containing name and arguments) is mandatory.
- The attempt was intended to create a Kanban task in workspace ~/kanban/scratch/scratch.

## Concepts
- tool schema validation
- API error handling
- Kanban integration

_Importance: 3 · Confidence: 1_
