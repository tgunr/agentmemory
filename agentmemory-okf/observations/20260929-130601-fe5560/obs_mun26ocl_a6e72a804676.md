---
type: CommandRun
title: Inspect inflight-turn helpers and submit user row persistence
description: grep returned no `_start_inflight_turn` in prompt_turn.py; sed showed user-row persist helpers in session_workdir.py
resource: agentmemory://observation/obs_mun26ocl_a6e72a804676
tags: ["submit-time persistence", "inflight turn", "session transcript DB", "commandrun"]
timestamp: 2026-09-29T19:17:52.959707+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The search found no `_start_inflight_turn` definitions in prompt_turn.py, suggesting those helpers live elsewhere or are named differently. The sed output exposed the submit-time user-row persistence flow: write to DB, stage on session, then adopt into the agent turn when content matches.

## Facts
- grep for `_start_inflight_turn` in /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py returned no matches
- `_write_submit_user_row` writes a user row to the transcript DB and stamps `_DB_PERSISTED_MARKER`/`_row_id`
- `_persist_submit_user_row` stages the durable dict on session["_submit_user_row"] when write succeeds
- `_adopt_submit_user_row` hands a staged row to the turn when its content matches the current text, updating row content if rewritten

## Concepts
- submit-time persistence
- inflight turn
- session transcript DB

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`

_Importance: 4 · Confidence: 1_
