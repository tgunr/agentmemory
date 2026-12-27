---
type: FileRead
title: methods_prompt.py session persistence and turn execution helpers
description: Lines 447-513: _persist_session_row_for_submit and _run_after_agent_ready
resource: agentmemory://observation/obs_mun25qx9_9bc7ab49870f
tags: ["session persistence", "deferred agent build", "turn lifecycle", "storage error handling", "fileread"]
timestamp: 2026-09-29T19:17:09.634852+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read a section of methods_prompt.py covering session row persistence on submit and the after-agent-ready turn thread body. The persistence function handles storage errors with specific error codes and cleans up session state on rejection. The turn thread waits for deferred builds and emits terminal errors on init failure.

## Facts
- _persist_session_row_for_submit lazily persists the DB row when a user sends a message; a branch becomes real here
- On storage failure, returns an error with code 5072 (storage unavailable), 5070 (disk full), or 5071 (write failure); releases the active session slot and clears inflight turn
- _run_after_agent_ready waits for a deferred agent build before running the turn; cancels or errors appropriately
- On build failure, emits a terminal turn error with error_surface code "agent_init_failed" (retryable) and sets running=False

## Concepts
- session persistence
- deferred agent build
- turn lifecycle
- storage error handling

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
