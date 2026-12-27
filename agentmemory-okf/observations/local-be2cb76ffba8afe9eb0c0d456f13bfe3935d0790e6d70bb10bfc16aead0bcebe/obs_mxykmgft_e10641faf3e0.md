---
type: Search
title: Workspace flag handling in Hermes kanban CLI
description: Grep of hermes_cli/kanban*.py for --workspace/arg parsing plus directory listing
resource: agentmemory://observation/obs_mxykmgft_e10641faf3e0
tags: ["argparse CLI flag parsing", "git worktree workspace isolation", "Hermes kanban task board", "search"]
timestamp: 2026-12-22T10:38:37.241637+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

The agent inspected how the Hermes kanban CLI resolves task workspaces to understand where to make or verify changes. The grep revealed the workspace abstraction lives mainly in hermes_cli/kanban.py and kanban_db_workspace.py, with argparse definitions in kanban_parser.py. This mapping helps edit workspace-related CLI behavior without breaking scratch/worktree/dir modes.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent, grepping hermes_cli/kanban_cli*.py and kanban*.py for workspace references filtered to arg/parser/--workspace/update (excluding test), capped at 30 lines, then listed hermes_cli/kanban* files; exit code 0.
- --workspace is parsed by _parse_workspace_flag into (kind, path|None) supporting prefixes scratch, worktree, worktree:<absolute-repo-path>, and dir:<path>; unknown values raise argparse.ArgumentTypeError (hermes_cli/kanban.py:68-82, 349).
- --branch is rejected with exit code 2 unless --workspace worktree (hermes_cli/kanban.py:354).
- kanban_parser.py defines --default-workdir and board-level --workspace help; each board has its own DB, workspaces directory, and dispatcher, and claiming a ready task prints the resolved workspace path.
- kanban_db_workspace.py contains workspace_git logic for worktree add, GC of archived-task workspaces, and help text for --workspace worktree:<absolute-repo-path> and dir:<path>.

## Concepts
- argparse CLI flag parsing
- git worktree workspace isolation
- Hermes kanban task board

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_parser.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_workspace.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_transfer.py`

_Importance: 3 · Confidence: 1_
