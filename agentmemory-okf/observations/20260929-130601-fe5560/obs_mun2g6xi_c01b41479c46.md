---
type: FileRead
title: Inspect _complete_turn_payload logic
description: Source of Hermes TUI gateway turn-completion payload handling
resource: agentmemory://observation/obs_mun2g6xi_c01b41479c46
tags: ["Hermes TUI gateway", "turn completion payload", "inflight turn lifecycle", "error surface", "streaming response transformation", "hosted-room terminal receipt", "fileread"]
timestamp: 2026-09-29T19:25:16.944778+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A code execution inspected the Hermes TUI gateway prompt-turn source and exposed how _complete_turn_payload constructs the authoritative message.complete payload. It manages inflight-turn retention or clearing, error surfacing, optional billing and rendered text, and terminal receipt attempts. This matters for debugging turn completion, resume replay, and partial or failed responses.

## Facts
- Located function _complete_turn_payload at line 857 in /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py.
- Signature: def _complete_turn_payload(session: dict, st: _TurnRun, status_note: str | None, cols: int).
- Docstring says it returns (payload, raw, status) for message.complete and retains or clears the inflight turn while settling the hosted-room terminal receipt.
- If result status is error, it builds an advisory {layer, code, retryable} error surface via build_error_surface_from_result before retaining the turn or constructing fallback text.
- It calls _turn_outcome(result, _error_surface) to get raw, status, and last_reasoning, applies bot-mode delivery text for bot-mode sessions, and builds payload with text, usage, and status.
- Optional payload fields include persisted_turn, reasoning, warning, response_previewed, response_transformed, billing/failure_reason, and rendered text from render_message(raw, cols).
- Under session["history_lock"], error status retains the failed turn: it may append an inflight delta for non-streaming results, calls _fail_inflight_turn, and sets st.error_retained and st.error_detail; non-error status clears the inflight turn.
- For error status, payload includes error, recoverable True, partial when partial text exists, and error_surface when built; a terminal callback marks receipt_attempted.
- The printed output was truncated after st.receipt_attempted = True by the 5500-character print limit, so the remainder of the function was not shown.

## Concepts
- Hermes TUI gateway
- turn completion payload
- inflight turn lifecycle
- error surface
- streaming response transformation
- hosted-room terminal receipt

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 5 · Confidence: 1_
