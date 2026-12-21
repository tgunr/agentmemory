---
type: FileRead
title: Read projects.py: _set_session_cwd and cmd_use docs
description: Lines 560-599 of 708 in projects.py skill script
resource: agentmemory://observation/obs_mtda02xu_a420b8589aee
tags: ["session-project binding", "sqlite3 state.db sessions table", "cwd update", "registry link-session", "Desktop sidebar project grouping", "CLI command implementation", "fileread"]
timestamp: 2026-08-28T18:19:18.112239+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Read the portion of the projects.py productivity skill script that implements session-to-project binding. It shows that nesting a session under a Desktop project requires both a registry link (link-session) and a state.db `cwd` update, which cmd_use consolidates into a single command. This clarifies the two-sided persistence model used by the projects skill.

## Facts
- File: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py (708 lines total, 29936 bytes); read with limit=40, offset=560; output truncated, continue at offset=600.
- _set_session_cwd(session_id, path) updates the `cwd` column in state.db's `sessions` table via sqlite3 UPDATE sessions SET cwd = ? WHERE id = ?.
- Returns status notes: "(state.db not found; skipped cwd update)", f"(no session row for {session_id}; skipped cwd update)", "session cwd -> {path}", or "(cwd update failed: {e})".
- Desktop sidebar groups a session under a project only when (1) session cwd matches project path AND (2) it is linked via link-session — both halves are required for history to nest.
- cmd_use(args, data) sets the project the current session is "in" for session history: (1) records session in project's `sessions` list (registry link, de-duplicated), (2) points session cwd in state.db at project path.
- cmd_use replaces a manual two-step workflow of sqlite3 UPDATE plus separate link-session call.
- Preceding helper at line 560 returns db if it exists else None (likely _state_db_path / db path helper).

## Concepts
- session-project binding
- sqlite3 state.db sessions table
- cwd update
- registry link-session
- Desktop sidebar project grouping
- CLI command implementation

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 3 · Confidence: 1_
