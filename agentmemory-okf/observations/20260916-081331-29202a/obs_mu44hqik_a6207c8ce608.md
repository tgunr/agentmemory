---
type: Error
title: kanban_show tool failed
description: Missing required task_id parameter
resource: agentmemory://observation/obs_mu44hqik_a6207c8ce608
tags: ["kanban management", "environment variables", "task tracking", "error"]
timestamp: 2026-09-16T13:14:50.875204+00:00
source: agentmemory
session_id: 20260916_081331_29202a
importance: 2
confidence: 0.9
---
# Summary

The attempt to display the kanban board failed because no task_id was provided and the HERMES_KANBAN_TASK environment variable is not set. This prevents the agent from viewing the current task context via the kanban tool.

## Facts
- The kanban_show tool was invoked without arguments.
- Error message: task_id is required (or set HERMES_KANBAN_TASK in the env)

## Concepts
- kanban management
- environment variables
- task tracking

_Importance: 2 · Confidence: 0.9_
