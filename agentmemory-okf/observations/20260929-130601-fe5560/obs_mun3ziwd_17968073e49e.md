---
type: CommandRun
title: Inspected _complete_turn_payload implementation in prompt_turn.py
description: execute_code ran sed/grep on hermes-agent tui_gateway files
resource: agentmemory://observation/obs_mun3ziwd_17968073e49e
tags: ["message.complete payload construction", "turn retention and inflight session state", "error surface descriptor", "terminal callback", "commandrun"]
timestamp: 2026-09-29T20:08:18.539164+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

An execute_code command extracted the body of _complete_turn_payload from prompt_turn.py to inspect how message.complete payloads are constructed. The output shows error-surface computation, bot-mode delivery text, turn receipt persistence, session history locking for failed-turn retention, and the terminal callback invocation, but was truncated before showing the MessageCompletePayload grep results.

## Facts
- Function _complete_turn_payload(session, st, status_note, cols) builds the message.complete payload dict at /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py lines 857-940
- On error status it retains the failed turn under session["history_lock"], sets payload error/recoverable/partial/error_surface, and records st.error_retained
- On non-error status it clears the inflight turn
- Terminal callback receives mapped status: interrupted->cancelled, error->failed, otherwise settled, plus raw text
- Payload can include text, usage, status, persisted_turn, reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered, and error fields

## Concepts
- message.complete payload construction
- turn retention and inflight session state
- error surface descriptor
- terminal callback

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
