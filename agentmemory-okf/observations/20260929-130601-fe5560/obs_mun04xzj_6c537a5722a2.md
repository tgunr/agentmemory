---
type: FileRead
title: Read _complete_turn_payload in prompt_turn.py
description: Lines 857-926 of prompt_turn.py define message.complete payload construction
resource: agentmemory://observation/obs_mun04xzj_6c537a5722a2
tags: ["TUI gateway", "message.complete protocol", "inflight turn lifecycle", "error surface", "resume replay", "Python", "fileread"]
timestamp: 2026-09-29T18:20:32.905423+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The observation reads the tail of the TUI gateway turn-completion helper. It documents how message.complete payloads are assembled from turn results, including error surfaces, billing blocks, rendered text, and inflight-turn state for resume/replay. This is relevant to gateway protocol correctness and client recovery behavior.

## Facts
- Function `_complete_turn_payload(session: dict, st: _TurnRun, status_note: str | None, cols: int)` returns `(payload, raw, status)` for `message.complete` and manages inflight-turn retention/clearing plus hosted-room terminal receipt.
- On error status, it builds an advisory descriptor with `agent.error_surface.build_error_surface_from_result(result, provider=..., model=...)`; import or build failures set `_error_surface` to None.
- It calls `_turn_outcome(result, _error_surface)` for raw/status/last_reasoning and applies `_bot_mode_delivery_text(raw, successful=status == "complete")` in bot mode.
- Payload includes `text`, `usage` from `_get_usage(agent)`, `status`, optional `persisted_turn`, `reasoning`, `warning`, `response_previewed`, `response_transformed`, `billing`/`failure_reason`, and `rendered` via `render_message(raw, cols)`.
- Under `session["history_lock"]`, for error status it appends an inflight delta when partial final text exists and differs from the error value and no assistant inflight text exists, calls `_fail_inflight_turn`, and sets `st.error_retained` and `st.error_detail`; non-error paths call `_clear_inflight_turn`.
- Error payloads include `error`, `recoverable=True`, optional `partial`, and `error_surface`; the terminal callback is invoked and `st.receipt_attempted` is set, but the observation output is truncated there.

## Concepts
- TUI gateway
- message.complete protocol
- inflight turn lifecycle
- error surface
- resume replay
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
