---
type: Search
title: Search for todo/tasks references
description: Scanning codebase and changelog for task/todo implementation details
resource: agentmemory://observation/obs_msg4zud7_9ac9ee3ab630
tags: ["task management", "cron jobs", "multi-profile scoping", "kanban ui", "i18n localization", "search"]
timestamp: 2026-08-05T13:42:45.057813+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 4
confidence: 1
---
# Summary

The user searched the repository for "todo" and "tasks" to understand the current implementation. The results reveal a significant presence in tests and a feature set involving task/cron job visibility, multi-profile scoping, and Kanban-style UI elements.

## Facts
- Multiple test files exist for todo/tasks: test_todo_live_frontend_static.py, test_todo_panel_cold_load_static.py, test_session_todo_state_route.py, and test_kanban_ui_static.py.
- Changelog entry 358 mentions a Tasks panel that can show scheduled cron jobs from other profiles in read-only mode.
- Changelog entry 482 mentions "Tasks" unread dots are scoped to the active profile to prevent ghost notifications in multi-profile setups.
- The Tasks system is closely integrated with the cron/scheduled jobs functionality.

## Concepts
- task management
- cron jobs
- multi-profile scoping
- kanban ui
- i18n localization

## Files
- `CHANGELOG.md`
- `tests/test_todo_live_frontend_static.py`
- `tests/test_todo_panel_cold_load_static.py`
- `tests/test_session_todo_state_route.py`
- `tests/test_kanban_ui_static.py`

_Importance: 4 · Confidence: 1_
