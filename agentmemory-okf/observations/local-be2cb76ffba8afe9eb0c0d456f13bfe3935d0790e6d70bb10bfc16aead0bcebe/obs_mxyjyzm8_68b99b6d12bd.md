---
type: Search
title: Search for "workspace: " usages in hermes_cli Python files
description: Grepped non-test Python files under hermes_cli/ for the literal pattern
resource: agentmemory://observation/obs_mxyjyzm8_68b99b6d12bd
tags: ["workspace management", "code search", "hermes_cli", "search"]
timestamp: 2026-12-22T10:20:22.352012+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

Performed a broad grep to locate where the literal "workspace: " string appears across the hermes_cli codebase. Results span Linear issue preview helpers, kanban workspace management/dispatch, TUI launch, web server media/file tickets, and session subcommands, indicating workspace is a cross-cutting concept in this project.

## Facts
- Command: grep -rn "workspace: " --include=*.py hermes_cli/ | grep -v test | head -30
- Exit code 0; duration 316ms
- Matches found in linear.py, sessions.py, linear_issue_preview.py, web_server_file_tickets.py, kanban_db_workspace.py, web_server_remote_media.py, kanban_worker_preflight.py, main_tui_launch.py, kanban_db_dispatch.py
- linear_issue_preview.py had the most matches: validate_issue_ref, _checked, _via, _fetch_raw, _issue_url, normalize_issue, _resolve, get_issue_preview
- kanban_db_workspace.py references scratch/worktree/parent scratch workspace cleanup
- kanban_db_dispatch.py contains workspace error reporting and _default_spawn(task, workspace, board)

## Concepts
- workspace management
- code search
- hermes_cli

## Files
- `hermes_cli/linear_issue_preview.py`
- `hermes_cli/kanban_db_workspace.py`
- `hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/web_routers/linear.py`
- `hermes_cli/subcommands/sessions.py`

_Importance: 2 · Confidence: 1_
