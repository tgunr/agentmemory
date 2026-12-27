---
type: FileRead
title: Read methods_prompt.py session persistence and turn execution logic
description: Lines 447-512 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun1bh3a_f09cc2596fc8
tags: ["Session persistence", "Turn thread execution", "Storage failure handling", "Error codes 5070/5071/5072", "fileread"]
timestamp: 2026-09-29T18:53:37.219689+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read a section of methods_prompt.py containing session persistence logic for submitted messages and the turn thread execution body. The code handles DB row creation on first message, classifies storage failures with specific error codes, releases session slots on failure, and waits for deferred agent builds before executing turns. This is core to resumable transcript behavior and in-flight turn management.

## Facts
- _persist_session_row_for_submit(rid, session, text=None, display_kind=None) lazily persists the DB row when the user sends a message, making a branch real
- Storage failure error codes: 5072 (session storage unavailable), 5070 (disk full), 5071 (general write failure)
- Uses describe_storage_failure from hermes_state_user_copy to classify storage errors
- On storage failure, releases session slot via _release_active_session_slot and sets running=False under history_lock
- _run_after_agent_ready is the turn thread body that waits for a deferred build to complete before running the prompt
- Agent initialization failure emits a terminal turn error with a retained snapshot for disconnected client resume
- References issue #111868 (freeze during first build must leave resumable transcript) and #63078

## Concepts
- Session persistence
- Turn thread execution
- Storage failure handling
- Error codes 5070/5071/5072

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
