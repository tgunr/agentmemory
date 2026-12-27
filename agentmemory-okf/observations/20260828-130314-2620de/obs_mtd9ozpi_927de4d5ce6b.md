---
type: FileRead
title: Read cmd_use function in projects.py
description: Lines 590-664 of project management CLI script
resource: agentmemory://observation/obs_mtd9ozpi_927de4d5ce6b
tags: ["session management", "project registry", "CLI command dispatch", "state.db integration", "fileread"]
timestamp: 2026-08-28T18:10:40.708420+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

The cmd_use function implements a single command combining registry session linking and state.db cwd update. It resolves session id from args or environment, de-duplicates session entries in the project registry, updates cwd via _set_session_cwd, and emits a CD marker for the calling agent to change working directory. Without --no-cd, it prints "CD: <path>" so subsequent tool calls operate inside the project folder.

## Facts
- Function cmd_use sets the current session's project context by recording session in project's sessions list (de-duplicated) and pointing session's cwd at project path in state.db
- Session id resolution order: --session arg > $HERMES_SESSION_ID > $HERMES_SESSION_KEY
- Prints machine-parseable "CD: <path>" marker unless --no-cd flag passed
- Checks for AGENTS.md in project path and reports if available
- Uses find_project, save_registry, _set_session_cwd helpers
- Links session with timestamp and note (default "active session")

## Concepts
- session management
- project registry
- CLI command dispatch
- state.db integration

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
