---
type: discovery
title: Tool Definition: todo_list
description: Schema and operational guidelines for task tracking
resource: agentmemory://observation/obs_mto6eszk_c77f5079ecf8
tags: ["task management", "hierarchical tasks", "state machine", "todo_list", "discovery"]
timestamp: 2026-09-05T09:24:14.526604+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260905_042408
importance: 5
confidence: 1
---
# Summary

The agent discovered the specification for the todo_list tool. This tool is used to manage complex, multi-step workflows by maintaining a structured checklist of tasks and subtasks.

## Facts
- The todo_list tool is designed for multi-step work (3+ steps).
- Supports hierarchical task structures via a 'parent' ID property.
- Supports status states: pending, in_progress, completed, cancelled.
- The 'merge' parameter determines if the list is updated or replaced.
- Operational rule: Only one item can be 'in_progress' at a time.

## Concepts
- task management
- hierarchical tasks
- state machine
- todo_list

_Importance: 5 · Confidence: 1_
