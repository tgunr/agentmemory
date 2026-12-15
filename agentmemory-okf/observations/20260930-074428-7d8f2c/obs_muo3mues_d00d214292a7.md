---
type: Error
title: Tool call validation error
description: Attempted to execute tool_call without required arguments
resource: agentmemory://observation/obs_muo3mues_d00d214292a7
tags: ["tool call schema", "API validation error", "error"]
timestamp: 2026-09-30T12:46:13.106403+00:00
source: agentmemory
session_id: 20260930_074428_7d8f2c
importance: 3
confidence: 0.9
---
# Summary

The agent attempted to invoke the tool_call tool providing only a task_id. The execution failed because the schema requires a 'calls' array to specify which tools to invoke.

## Facts
- The tool_call function failed due to a missing 'calls' parameter
- Expected input format: an array of objects containing name and arguments

## Concepts
- tool call schema
- API validation error

_Importance: 3 · Confidence: 0.9_
