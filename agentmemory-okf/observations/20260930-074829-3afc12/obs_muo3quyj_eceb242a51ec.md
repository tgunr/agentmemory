---
type: Error
title: Invalid tool_call input
description: Missing required 'calls' array in tool_call request
resource: agentmemory://observation/obs_muo3quyj_eceb242a51ec
tags: ["tool calling API", "malformed request", "error"]
timestamp: 2026-09-30T12:49:20.439164+00:00
source: agentmemory
session_id: 20260930_074829_3afc12
importance: 2
confidence: 0.9
---
# Summary

The attempt to use the tool_call tool failed because the input structure was malformed. The engine expected an array of calls rather than a task_id parameter.

## Facts
- The tool_call tool was invoked with task_id: /think
- The API returned an error stating 'calls' (an array of {name, arguments}) is required

## Concepts
- tool calling API
- malformed request

_Importance: 2 · Confidence: 0.9_
