---
type: CommandRun
title: Inspected workspace flag handling in kanban CLI
description: Terminal grep of hermes_cli/kanban.py found workspace parsing, validation, and task-claiming logic
resource: agentmemory://observation/obs_mxykinr0_0381fe3789fe
tags: ["workspace resolution", "argparse argument validation", "kanban task claiming", "git worktrees", "commandrun"]
timestamp: 2026-12-22T10:35:40.092294+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected workspace handling in the kanban CLI. It found a workspace parser supporting scratch and path-based worktree or directory modes, branch restriction to worktrees, and workspace assignment during task claiming. This helps understand how tasks are assigned isolated workspace paths.

## Facts
- Ran grep -n workspace hermes_cli/kanban.py from /home/davec/.hermes/hermes-agent; exit code 0 with no error.
- kanban.py imports hermes_cli.kanban_db_workspace as kbw at line 22.
- _parse_workspace_flag at line 67 maps --workspace to a tuple of kind and optional path, supporting scratch, worktree, worktree:path, and dir:path forms.
- The parser rejects a prefix without a path and raises for unknown --workspace values.
- CLI code enforces that --branch is valid only with --workspace worktree around line 354 and passes workspace kind, path, and branch name around line 367.
- Claiming resolves the workspace with kbw.resolve_workspace(task), stores it with kbw.set_workspace_path(conn, task.id, str(workspace)), and prints the claimed task id and workspace path.

## Concepts
- workspace resolution
- argparse argument validation
- kanban task claiming
- git worktrees

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`

_Importance: 2 · Confidence: 1_
