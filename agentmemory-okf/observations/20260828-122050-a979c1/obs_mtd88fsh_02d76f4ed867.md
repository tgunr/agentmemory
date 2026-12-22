---
type: file_edit
title: Add cmd_use command and state.db cwd helpers to projects.py
description: Hermes projects CLI — links session to project registry and sets session cwd in state.db
resource: agentmemory://observation/obs_mtd88fsh_02d76f4ed867
tags: ["state.db", "sqlite3 session cwd", "cmd_use", "Hermes project registry", "Desktop sidebar session grouping", "session linking", "file_edit"]
timestamp: 2026-08-28T17:29:48.782896+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 6
confidence: 1
---
# Summary

A replace-mode patch added three functions to projects.py: _state_db_path to locate state.db under HERMES_HOME, _set_session_cwd to update a session's cwd in state.db via sqlite3, and cmd_use which links a session to a project in the registry and points the session's cwd at the project path so the Desktop sidebar groups history under the project. This consolidates what previously required a manual sqlite3 UPDATE plus a separate link-session call.

## Facts
- Patched file: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
- Added _state_db_path() returning $HERMES_HOME/state.db (defaults ~/.hermes/state.db) or None if missing
- Added _set_session_cwd() running UPDATE sessions SET cwd = ? WHERE id = ? via sqlite3
- Added cmd_use() that resolves session id via --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY
- cmd_use() de-duplicates registry link in project sessions list and updates session cwd so Desktop sidebar groups history under the project
- Diff inserted after line 546 following the unlinked-session print in the same file

## Concepts
- state.db
- sqlite3 session cwd
- cmd_use
- Hermes project registry
- Desktop sidebar session grouping
- session linking

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 6 · Confidence: 1_
