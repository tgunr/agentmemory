---
type: Error
title: kanban_show failed: missing task_id
description: Attempt to view kanban board failed due to missing parameter
resource: agentmemory://observation/obs_mucxsdds_67ed0da9aa60
tags: ["kanban board", "environment variables", "error handling", "error"]
timestamp: 2026-09-22T17:17:05.342190+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 2
confidence: 0.9
---
# Summary

The attempt to call kanban_show with an empty input resulted in a validation error. The tool requires a specific task identifier to function.

## Facts
- The tool kanban_show requires a task_id argument
- Alternatively, task_id can be provided via HERMES_KANBAN_TASK environment variable

## Concepts
- kanban board
- environment variables
- error handling

_Importance: 2 · Confidence: 0.9_
