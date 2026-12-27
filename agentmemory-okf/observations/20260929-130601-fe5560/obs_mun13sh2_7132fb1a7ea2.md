---
type: CommandRun
title: Found user message persistence functions in session_workdir.py
description: grep output showing _write_submit_user_row and _persist_submit_user_row implementations
resource: agentmemory://observation/obs_mun13sh2_7132fb1a7ea2
tags: ["message persistence", "session state management", "crash recovery", "transcript writing", "commandrun"]
timestamp: 2026-09-29T18:47:38.721526+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent ran grep commands to locate message persistence functions across the hermes-agent codebase. The relevant output came from session_workdir.py lines 459-496, revealing _write_submit_user_row and _persist_submit_user_row, which handle writing user turns to the session transcript at submit time, before the agent build completes. This is part of a crash-persistence design ensuring user messages are durably stored even if the app quits during a slow first build.

## Facts
- Path inspected: /Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py
- _write_submit_user_row(session, text, display_kind) writes user turn to transcript via db.append_message and returns a durable dict stamped with _DB_PERSISTED_MARKER and _row_id, without attaching it to the session slot
- _persist_submit_user_row(session, text, display_kind) calls _write_submit_user_row at send time before agent build, stores result in session["_submit_user_row"], and pops any stale entry on failure (#111868 fix for frozen app crash persist leaving session row with no message)
- First grep for def add_assistant|add_user|insert_message|save_turn in hermes_state/ returned no visible output
- SyntaxWarning raised: "|" is an invalid escape sequence in the grep pattern string
- Exit code 0, output truncated at 2682 bytes total

## Concepts
- message persistence
- session state management
- crash recovery
- transcript writing

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 5 · Confidence: 1_
