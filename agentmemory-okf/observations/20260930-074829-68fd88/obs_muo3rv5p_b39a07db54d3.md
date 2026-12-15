---
type: Error
title: Tool call error: missing 'calls' array
description: Attempt to create task via tool_call failed
resource: agentmemory://observation/obs_muo3rv5p_b39a07db54d3
tags: ["tool call schema", "API error handling", "error"]
timestamp: 2026-09-30T12:50:07.355863+00:00
source: agentmemory
session_id: 20260930_074829_68fd88
importance: 3
confidence: 0.9
---
# Summary

An attempt to use the tool_call tool to create a task failed because the input structure was incorrect. The tool expects a 'calls' array containing specific method names and arguments rather than direct parameters.

## Facts
- The tool_call function was invoked with 'assignee', 'board', and 'body' as top-level keys.
- The tool returned an error indicating that 'calls' (an array of {name, arguments}) is a required parameter.

## Concepts
- tool call schema
- API error handling

_Importance: 3 · Confidence: 0.9_
