---
type: CommandRun
title: Extracted PersistedTurn class and _complete_turn_payload function
description: Grep output from events.py and prompt_turn.py in hermes-agent tui_gateway
resource: agentmemory://observation/obs_mun199yf_ab8d7addcb75
tags: ["message.complete payload construction", "PersistedTurn row tracking", "turn completion and terminal receipt", "commandrun"]
timestamp: 2026-09-29T18:51:54.657952+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran a Python snippet using grep to inspect the PersistedTurn payload class and the _complete_turn_payload function. This reveals how the agent constructs message.complete payloads, including error surfaces, persisted turn receipts, billing blocks, and rendered output, which is central to turn completion and terminal receipt logic.

## Facts
- class PersistedTurn(Payload) at events.py:170 with fields row_ids: list[int], complete: bool, user_row_id: int | None, final_assistant_row_id: int | None
- MessageCompletePayload(Payload) at events.py:183 with fields including text, usage, status, reasoning, warning, billing, failure_reason, rendered, error, recoverable, error_surface
- def _complete_turn_payload(session, st, status_note, cols) at prompt_turn.py:857 builds (payload, raw, status) for message.complete
- _complete_turn_payload computes error surface, calls _turn_outcome, handles bot mode delivery, persisted_turn receipt, billing blocks, rendered text, response_previewed/transformed flags
- payload keys include text, usage, status, persisted_turn, reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered

## Concepts
- message.complete payload construction
- PersistedTurn row tracking
- turn completion and terminal receipt

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 5 · Confidence: 1_
