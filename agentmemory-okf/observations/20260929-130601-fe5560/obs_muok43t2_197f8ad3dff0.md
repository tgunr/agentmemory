---
type: Search
title: _write_submit_user_row staged row persistence logic
description: Reading tui_gateway/session_workdir.py lines 575-612
resource: agentmemory://observation/obs_muok43t2_197f8ad3dff0
tags: ["message persistence", "session_workdir", "durable row stamp", "busy-queue accept", "_DB_PERSISTED_MARKER", "search"]
timestamp: 2026-09-30T20:27:30.977979+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The observation shows _write_submit_user_row, which persists submitted user turns to the transcript database and returns a stamped, durable dict without attaching it to the shared session slot. It serves as the write half shared with busy-queue accept logic and records the owning session key so later addressers can find the row even if rotation occurs mid-turn. This is central to understanding how user messages are durably persisted before agent processing begins.

## Facts
- Function _write_submit_user_row defined at line 575 in session_workdir.py
- Returns a durable dict stamped with _DB_PERSISTED_MARKER/_row_id WITHOUT slotting it on the session
- Write half of _persist_submit_user_row, shared by busy-queue accept which attaches dict to queue envelope
- accept_metadata merges into display_metadata; marker retired by reopen_session (#125577)
- Returns None when no session_key, non-text/empty text, store unavailable, or failed write
- Uses _session_db(session), _submit_row_target_key(session), and db.append_message() to persist
- Sets staged[_DB_PERSISTED_MARKER] = True and staged[_SUBMIT_ROW_SESSION_KEY] = target before returning
- _persist_submit_user_row starts at line 615

## Concepts
- message persistence
- session_workdir
- durable row stamp
- busy-queue accept
- _DB_PERSISTED_MARKER

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_
