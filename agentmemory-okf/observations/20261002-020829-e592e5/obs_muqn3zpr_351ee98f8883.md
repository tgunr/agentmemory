---
type: Search
title: Search for 'default_workdir' usage
description: Locating implementation and testing of board default working directories
resource: agentmemory://observation/obs_muqn3zpr_351ee98f8883
tags: ["workspace scoping", "path validation", "Kanban plugin API", "default_workdir", "search"]
timestamp: 2026-10-02T07:26:58.189188+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

Searched the codebase for 'default_workdir' to understand how workspace directories are scoped and validated within the Kanban plugin. The results show that it acts as a primary anchor for task workspaces and must be validated as an absolute path.

## Facts
- The term 'default_workdir' is central to the Kanban plugin's board and task scoping logic.
- Implementation in plugin_api.py handles validation, ensuring it is an absolute existing directory or falls back to primary_path.
- kanban_db_workspace.py uses default_workdir as an anchor for task.workspace_path.
- Tests exist in test_kanban_db.py and test_kanban_transfer.py covering board-level workspace settings.

## Concepts
- workspace scoping
- path validation
- Kanban plugin API
- default_workdir

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_transfer.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_workspace.py`

_Importance: 5 · Confidence: 1_
