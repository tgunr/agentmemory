---
type: Error
title: Tool call error: Incorrect invocation of kanban_create
description: Attempted to call kanban_create through a tool_call wrapper
resource: agentmemory://observation/obs_muo3n7uu_3346049dab3b
tags: ["tool invocation", "direct tool call", "kanban management", "error"]
timestamp: 2026-09-30T12:46:30.533641+00:00
source: agentmemory
session_id: 20260930_074428_8171dd
importance: 3
confidence: 1
---
# Summary

The agent attempted to use a deferred tool call mechanism for a tool that must be called directly. This resulted in a runtime error preventing the creation of the kanban task.

## Facts
- The user attempted to use 'tool_call' to invoke 'kanban_create'
- The error indicates 'kanban_create' is a directly-listed tool and should not be deferred
- Target task_id: t_39a7202a

## Concepts
- tool invocation
- direct tool call
- kanban management

_Importance: 3 · Confidence: 1_
