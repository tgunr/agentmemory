---
type: CommandRun
title: Explored workspace references and functions in kanban_ops.py
description: Ran grep for workspace and function definitions in hermes-agent/hermes_cli/kanban_ops.py
resource: agentmemory://observation/obs_mxykmgrl_235c40455892
tags: ["kanban operations", "workspace cleanup", "garbage collection", "Python CLI", "commandrun"]
timestamp: 2026-12-22T10:38:37.665046+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command searched kanban_ops.py for "workspace" references and listed all top-level function definitions. The output reveals that _cmd_gc manages workspace garbage collection for archived tasks, supporting both worktree and scratch workspace kinds, and that workspace-related logic is spread across imports, task spawning, and cleanup routines.

## Facts
- Command ran in /home/davec/.hermes with exit code 0
- File inspected: hermes-agent/hermes_cli/kanban_ops.py
- "workspace" appears at lines 18 (import of kanban_db_workspace as kbw), 76 (task spawn dict with workspace key), and lines 282-327 inside _cmd_gc
- _cmd_gc (line 281) removes archived tasks' scratch workspaces, old events, and old worker logs; handles worktree and scratch workspace kinds
- Function definitions found at lines 22, 32, 43, 60, 148, 245, 281 (_cmd_gc), 332 (_cmd_repair)

## Concepts
- kanban operations
- workspace cleanup
- garbage collection
- Python CLI

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_ops.py`

_Importance: 5 · Confidence: 1_
