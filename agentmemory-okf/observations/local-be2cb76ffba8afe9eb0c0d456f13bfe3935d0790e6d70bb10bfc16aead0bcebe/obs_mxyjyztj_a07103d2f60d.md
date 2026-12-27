---
type: Search
title: Search for "workspace_kind" usage across hermes_cli Python files
description: grep -rln across hermes_cli/ directory
resource: agentmemory://observation/obs_mxyjyztj_a07103d2f60d
tags: ["workspace_kind", "kanban workspace", "code search", "search"]
timestamp: 2026-12-22T10:20:22.615016+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A grep search located all Python files in hermes_cli/ that reference "workspace_kind", returning 12 kanban-related modules. This identifies the scope of code that may need updates when modifying workspace kind behavior.

## Facts
- Found 12 files containing "workspace_kind": kanban_db_graph.py, kanban_db_connect.py, kanban_output.py, kanban_transfer.py, kanban_swarm.py, kanban_db.py, kanban_db_context.py, kanban_db_workspace.py, kanban_db_project_link.py, kanban.py, kanban_ops.py, kanban_db_dispatch.py
- Search scoped to *.py files under hermes_cli/
- Command exited successfully with code 0

## Concepts
- workspace_kind
- kanban workspace
- code search

## Files
- `hermes_cli/kanban_db_graph.py`
- `hermes_cli/kanban_db_connect.py`
- `hermes_cli/kanban_output.py`
- `hermes_cli/kanban_transfer.py`
- `hermes_cli/kanban_swarm.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban_db_context.py`
- `hermes_cli/kanban_db_workspace.py`
- `hermes_cli/kanban_db_project_link.py`
- `hermes_cli/kanban.py`
- `hermes_cli/kanban_ops.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
