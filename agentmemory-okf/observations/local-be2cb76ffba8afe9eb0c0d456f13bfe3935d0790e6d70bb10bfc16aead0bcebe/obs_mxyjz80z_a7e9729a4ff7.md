---
type: FileRead
title: Read kanban_db_workspace.py worktree resolution logic
description: Lines 740-860 covering _resolve_worktree_workspace and resolve_workspace
resource: agentmemory://observation/obs_mxyjz80z_a7e9729a4ff7
tags: ["git worktree", "kanban workspace resolution", "cross-task provenance", "fileread"]
timestamp: 2026-12-22T10:20:33.251567+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Read the worktree resolution section of kanban_db_workspace.py. The code guards against cross-task branch reuse when decompose children inherit a parent workspace_path, falling back to a per-task worktree under .worktrees. resolve_workspace dispatches by workspace kind (worktree/scratch/dir) with absolute-path enforcement.

## Facts
- File: hermes_cli/kanban_db_workspace.py
- _resolve_worktree_workspace handles requested paths that are existing linked worktree checkouts of a different task's branch by falling back to repo_root/.worktrees/task.id
- Decompose children inherit root's workspace_path verbatim, so siblings all point to same path — fallback prevents cross-task provenance corruption
- resolve_workspace supports kinds: worktree, scratch (path-stable at board-root/workspaces/id), dir (absolute path required)
- worktree with repo-root workspace_path anchors at repo/.worktrees/id; concrete path created/reused; none -> board default_workdir (raises if unset)
- scratch with explicit path requires absolute path (relative paths rejected as confused-deputy traversal)
- worktree result persisted via set_workspace_path

## Concepts
- git worktree
- kanban workspace resolution
- cross-task provenance

## Files
- `hermes_cli/kanban_db_workspace.py`

_Importance: 5 · Confidence: 1_
