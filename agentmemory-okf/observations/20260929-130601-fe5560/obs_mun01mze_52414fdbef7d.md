---
type: FileRead
title: Read session persistence and turn thread code in methods_prompt.py
description: Lines 447-512 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun01mze_52414fdbef7d
tags: ["Session persistence", "Turn thread management", "Error handling with error codes", "Concurrency slot release", "fileread"]
timestamp: 2026-09-29T18:17:58.677030+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read a section of methods_prompt.py covering session persistence on message submit and the post-agent-ready turn thread. The code shows how storage failures are handled with specific error codes and how session slots are released when a prompt is rejected, plus how slow agent builds are waited on with bounded caps and retryable error surfaces.

## Facts
- Function _persist_session_row_for_submit (line 447) lazily persists the DB row when the user sends a message; a branch becomes real here per issue #111868
- Storage failures produce error codes 5072 (unavailable), 5070 (disk full), 5071 (general), each with failure gloss and action via describe_storage_failure
- On persist failure, the session slot is released under history_lock: running=False, last_active updated, _hosted_room_task popped, _clear_inflight_turn and _release_active_session_slot called
- Function _run_after_agent_ready (line 490) is the turn thread body that waits for a deferred build per issue #63078, then runs or emits terminal turn error
- Agent init failure emits _emit_terminal_turn_error with error_surface {layer: runtime, code: agent_init_failed, retryable: True}

## Concepts
- Session persistence
- Turn thread management
- Error handling with error codes
- Concurrency slot release

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
