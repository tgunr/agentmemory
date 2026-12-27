---
type: FileRead
title: Read methods_prompt.py session submit and storage error handling
description: Lines 432-500 of the TUI gateway prompt method module
resource: agentmemory://observation/obs_mun2nk28_7334a6cd09cb
tags: ["Python", "TUI gateway", "prompt submission", "session storage failure handling", "history truncation", "fileread"]
timestamp: 2026-09-29T19:31:00.555399+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The read covered TUI gateway prompt submission and session persistence logic in methods_prompt.py. It shows how storage failures are converted into user-visible error codes and how a rejected prompt releases its session slot so it cannot be treated as an active turn.

## Facts
- Read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py starting at line 432 with limit 130.
- Viewed session history truncation and rebind row-id cleanup near line 432-437, including setting session history_version and mapping dropped row ids to None.
- Found _storage_error_data helper that returns a machine-readable dict with code, cause, and details from storage_failure_details(raw).
- Found _persist_session_row_for_submit lazily persists a DB row when a user submits, then persists branch seed and submit user row.
- Defined storage failure responses: 5072 when session DB row cannot be ensured, 5070 when disk_full, and 5071 for other write failures; messages tell the user the message was not saved and what to do.
- On rejected prompt, resets session running, updates last_active, clears _hosted_room_task and inflight turn, and releases the active session slot.
- Found _run_after_agent_ready as the turn thread body that waits via _wait_agent_for_prompt before running, with cancellation and build-failure handling referenced to issue #63078.

## Concepts
- Python
- TUI gateway
- prompt submission
- session storage failure handling
- history truncation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
