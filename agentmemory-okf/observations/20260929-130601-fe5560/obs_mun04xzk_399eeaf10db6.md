---
type: FileRead
title: Read session_workdir.py lines 486-545
description: User message persistence and staging logic in TUI gateway
resource: agentmemory://observation/obs_mun04xzk_399eeaf10db6
tags: ["session persistence", "user message staging", "crash persistence", "_pending_cli_user_message", "database row management", "fileread"]
timestamp: 2026-09-29T18:20:32.905476+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read lines 486-545 of session_workdir.py showing how user messages are persisted at submit time before the agent build completes. The code stages a user row, then adopts it into the turn via _pending_cli_user_message, preventing empty session rows if the app crashes during a slow initial build (bug #111868). Includes the _workdir_owner_db context manager for database session handling.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py (667 total lines, 36630 bytes)
- Read offset 486 with limit 60, showing lines 486-545
- _persist_submit_user_row writes the submitted user turn at send time before agent build; prevents empty session row when quitting during slow first build (issue #111868)
- _adopt_submit_user_row hands the staged submit row to the turn via agent._pending_cli_user_message, updating DB content if prologue rewrote the prompt
- _workdir_owner_db context manager acquires session DB from profile_home/state.db or falls back to _get_db()
- Failed writes stage nothing so crash persist writes the row as before

## Concepts
- session persistence
- user message staging
- crash persistence
- _pending_cli_user_message
- database row management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 4 · Confidence: 1_
