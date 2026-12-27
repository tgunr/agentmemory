---
type: FileRead
title: Read methods_prompt.py lines 60-89
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_muokbgrs_7ccb111ba91d
tags: ["durable transcript loading", "session history reconstruction", "live-replay transcript", "message row IDs", "conversation repair alternation", "fileread"]
timestamp: 2026-09-30T20:33:15.685080+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read lines 60-89 of methods_prompt.py, revealing _find_user_turn_by_row_id and _load_durable_truncation_history functions. The latter loads durable live-replay transcripts from the session database with a documented stale-key hazard when compression rotation moves the live tip off session_key (referencing issue #123545). File is 1274 lines; output was truncated and more content is available at offset=90.

## Facts
- Read lines 60-89 of 1274 total lines (66390 bytes); output truncated, hint: use offset=90 to continue
- _find_user_turn_by_row_id returns (user_ordinal, history_index) tuple or None for a target_row_id
- _load_durable_truncation_history loads durable live-replay transcript, returns None when it cannot be proven safe
- Uses _submit_row_target_key(session) or fallback_sid as session_key; calls db.get_messages_as_conversation(session_key, repair_alternation=..., include_row_ids=True)
- Comment notes stale-key hazard: compression rotation moves live tip off session_key, causing transcript without continuation (issue #123545)

## Concepts
- durable transcript loading
- session history reconstruction
- live-replay transcript
- message row IDs
- conversation repair alternation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
