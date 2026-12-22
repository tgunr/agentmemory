---
type: FileRead
title: Read session_workdir.py persistence logic lines 486-552
description: Reading session_workdir.py in hermes-agent TUI gateway
resource: agentmemory://observation/obs_mun0zgpd_5605fdec0128
tags: ["session persistence", "user message submission", "crash recovery", "profile-aware database", "context manager", "fileread"]
timestamp: 2026-09-29T18:44:16.845465+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a section of session_workdir.py containing user message submission and persistence logic. The code handles writing user turns at send time (before the agent build finishes) to prevent orphaned session rows when the app crashes during a slow first build. It also manages profile-aware database access via _workdir_owner_db and _session_db context managers, with content update logic for rewritten prompts.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py
- Read offset 486 with limit 130; output truncated around line 552
- _persist_submit_user_row writes the submitted user turn at send time, before agent build, to avoid orphaned session rows if the app crashes during a slow first build (#111868)
- _adopt_submit_user_row hands the submitted row to the turn as its user dict when content matches, updating durable transcript and api_content sidecar for rewritten prompts
- _WORKDIR_DB_OPEN_FAILED is a sentinel object yielded when the profile db fails to open
- _workdir_owner_db context manager acquires state.db from profile_home or falls back to _get_db(); _session_db is a wrapper around it
- Functions reference agent.session_persistence._durable_content and _persist_lock for database updates and locking

## Concepts
- session persistence
- user message submission
- crash recovery
- profile-aware database
- context manager

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 4 · Confidence: 1_
