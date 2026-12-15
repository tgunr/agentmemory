---
type: Error
title: Tool call validation error
description: Failed attempt to create a task via tool_call
resource: agentmemory://observation/obs_muo3rdd1_0e645edd7ea1
tags: ["tool schema validation", "API error handling", "task management", "error"]
timestamp: 2026-09-30T12:49:44.291716+00:00
source: agentmemory
session_id: 20260930_074829_68fd88
importance: 3
confidence: 1
---
# Summary

The agent attempted to create a task using the tool_call tool but provided an incorrect schema. The tool expects a 'calls' array containing tool names and arguments rather than direct task properties.

## Facts
- The tool_call was invoked with top-level task parameters instead of a calls array.
- Error message: tool_call requires 'calls' (an array of {name, arguments})
- Target task ID: t_39a7202a

## Concepts
- tool schema validation
- API error handling
- task management

_Importance: 3 · Confidence: 1_
