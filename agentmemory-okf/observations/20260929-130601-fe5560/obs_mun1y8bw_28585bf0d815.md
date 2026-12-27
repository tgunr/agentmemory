---
type: FileRead
title: Inspect tui_gateway events contracts, _emit signature, and _lock_in_submit_turn
description: Read-only code inspection of TUI gateway event/prompt internals
resource: agentmemory://observation/obs_mun1y8bw_28585bf0d815
tags: ["TurnStatus", "event emission", "submit turn admission", "history truncation", "fileread"]
timestamp: 2026-09-29T19:11:18.950918+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Inspected three TUI gateway modules to understand event contract definitions, the _emit helper, and submit-turn locking flow. _lock_in_submit_turn guards against concurrent subagent runs and invalid truncation before marking a session turn as running.

## Facts
- contracts/events.py defines TurnStatus WireEnum with complete, error, interrupted values
- contracts/events.py defines ErrorSurface payload with layer, code, retryable, provider, model, resets_at, extra allowed
- contracts/events.py defines BillingBlock payload for billing links
- server.py _emit signature is _emit(event: str, sid: str, payload: dict | None = None) -> bool
- methods_prompt.py _lock_in_submit_turn returns (err, survivor_fields)
- _lock_in_submit_turn refuses watch-child races and malformed truncation, applies history cut, marks turn running and in flight
- Lazy watch sessions with active child run return error 4009 (subagent still running)
- Retiring backend returns error 5035 (reconnect required)

## Concepts
- TurnStatus
- event emission
- submit turn admission
- history truncation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
