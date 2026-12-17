---
type: Search
title: Search for Kanban configuration parameters
description: Grep for runtime, limits, and assignee settings in kanban modules
resource: agentmemory://observation/obs_muqnjdeo_d6dc8ca2dae1
tags: ["configuration management", "Kanban workflow", "Python grep", "default settings", "search"]
timestamp: 2026-10-02T07:38:55.773884+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The user searched the hermes_cli codebase to identify how various Kanban configuration settings are defined, read, and applied. This reveals the internal structure of the kanban configuration schema and how defaults are handled across different modules.

## Facts
- Found implementations for `max_in_progress`, `failure_limit`, `default_assignee`, and `max_runtime_seconds`.
- `kanban.max_in_progress` is loaded via `load_config_readonly()` in `kanban_db_dispatch.py`.
- `failure_limit` is used in `kanban_diagnostics.py` and defaults to `DEFAULT_CONFIG["failure_threshold"]`.
- `default_assignee` is handled in `kanban_ops.py` and `kanban_decompose.py`.
- `max_runtime_seconds` is utilized in `kanban_db_dispatch.py` and `kanban_db.py` for terminal timeouts.

## Concepts
- configuration management
- Kanban workflow
- Python grep
- default settings

## Files
- `hermes_cli/kanban_db_connect.py`
- `hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban_decompose.py`
- `hermes_cli/kanban_diagnostics.py`
- `hermes_cli/kanban_ops.py`
- `hermes_cli/kanban_parser.py`
- `hermes_cli/kanban.py`

_Importance: 5 · Confidence: 1_
