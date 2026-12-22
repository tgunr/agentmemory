---
type: Error
title: kanban_show failed: missing task_id
description: Tool called with empty input, required task_id not provided
resource: agentmemory://observation/obs_mujvtml3_dd31124cb8ac
tags: ["kanban task management", "HERMES_KANBAN_TASK environment variable", "task_id parameter validation", "error"]
timestamp: 2026-09-27T13:56:27.923476+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 2
confidence: 1
---
# Summary

The kanban_show tool was invoked without a task_id parameter, causing it to return an error. The system requires either a task_id argument or the HERMES_KANBAN_TASK environment variable to be set. No task context was available to display.

## Facts
- Tool: kanban_show
- Input: {} (empty object)
- Error: task_id is required (or set HERMES_KANBAN_TASK in the env)
- Hook: post_tool_call

## Concepts
- kanban task management
- HERMES_KANBAN_TASK environment variable
- task_id parameter validation

_Importance: 2 · Confidence: 1_
