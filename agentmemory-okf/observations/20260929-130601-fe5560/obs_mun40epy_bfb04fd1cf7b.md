---
type: CommandRun
title: Inspected session_workdir.py cwd and session DB logic
description: Ran sed to print lines 176-210 and 552-600 of tui_gateway/session_workdir.py
resource: agentmemory://observation/obs_mun40epy_bfb04fd1cf7b
tags: ["session cwd resolution", "launch directory artifact detection", "persisted session cwd", "dead cwd healing", "profile-aware session database", "history rewind", "commandrun"]
timestamp: 2026-09-29T20:08:59.778378+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran Python code to print sections of session_workdir.py, revealing how session cwd is resolved, detected as a launch artifact, persisted to the database, and healed when deleted. The _session_db function provides profile-aware database access, and _rewind_active_session_history rewinds user turns via SessionDB.rewind_user_turn for persistent sessions or warm history for keyless sessions.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py
- _session_cwd returns session["cwd"] if present, else falls back to _completion_cwd()
- _LAUNCH_CWD_NOT_A_WORKSPACE = {"desktop"}: launch directory is not treated as a user workspace
- _context_cwd_is_launch_artifact detects cwd from app launch rather than user intent (no explicit_cwd and source is desktop)
- _persisted_session_cwd stamps cwd on session DB row; returns None for launch-dir artifact, otherwise session's own cwd
- _heal_dead_cwd resolves a cwd inside a deleted directory by walking up ancestors to common git root; local backends only
- _session_db yields profile-aware SessionDB; remote/profile sessions use their own state.db, else shared _get_db() handle
- _rewind_active_session_history rewinds one user turn; persistent sessions use SessionDB.rewind_user_turn with durable transcript as authority

## Concepts
- session cwd resolution
- launch directory artifact detection
- persisted session cwd
- dead cwd healing
- profile-aware session database
- history rewind

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_
