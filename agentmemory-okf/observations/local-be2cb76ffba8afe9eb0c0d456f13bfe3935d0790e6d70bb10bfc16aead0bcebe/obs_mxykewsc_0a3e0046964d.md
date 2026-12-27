---
type: CommandRun
title: Grep search for workspace_path and workspace_kind references
description: Searched kanban.py, kanban_ops.py, and kanban_db_project_link.py in hermes-agent
resource: agentmemory://observation/obs_mxykewsc_0a3e0046964d
tags: ["workspace_path", "workspace_kind", "kanban", "worktree", "scratch", "database project link", "commandrun"]
timestamp: 2026-12-22T10:32:45.180433+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal grep searched three kanban module files for references to workspace_path, workspace_kind, and default_workdir. The matches show these fields are used in task creation, workspace display formatting, database queries, worktree/scratch path resolution, and inter-task project linking. This maps the locations where workspace configuration is read and written across the kanban codebase.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent with exit code 0
- kanban.py:367 passes workspace_kind=ws_kind, workspace_path=ws_path, branch_name=branch_name
- kanban.py:511 builds workspace display string from task.workspace_kind and task.workspace_path
- kanban.py:745 calls kbw.set_workspace_path(conn, task.id, str(workspace))
- kanban_ops.py:292 selects id, workspace_kind, workspace_path, branch_name FROM tasks
- kanban_ops.py:296 branches on row["workspace_kind"] == "worktree"
- kanban_ops.py:307 branches on row["workspace_kind"] != "scratch"
- kanban_db_project_link.py:40 accepts child_workspace_kind and child_workspace_path parameters
- kanban_db_project_link.py:51 checks if source_task.workspace_kind == "dir"

## Concepts
- workspace_path
- workspace_kind
- kanban
- worktree
- scratch
- database project link

## Files
- `hermes_cli/kanban.py`
- `hermes_cli/kanban_ops.py`
- `hermes_cli/kanban_db_project_link.py`

_Importance: 4 · Confidence: 1_
