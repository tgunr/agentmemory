---
type: FileRead
title: Read events.py contract defining turn stream events and payloads
description: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py lines 100 onward (truncated)
resource: agentmemory://observation/obs_mun0eyu0_309e56bca3a3
tags: ["event contract", "payload schemas", "turn streaming", "WireEnum", "fileread"]
timestamp: 2026-09-29T18:28:20.565180+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the events.py contract file showing turn stream event definitions including StreamDeltaPayload, MessageInterimPayload, TurnStatus enum, ErrorSurface, BillingBlock, PersistedTurn, and MessageCompletePayload. This establishes the wire protocol for assistant turn streaming, reasoning deltas, interim messages, and turn completion status in the TUI gateway.

## Facts
- Defines events: notice, message.start, message.delta, reasoning.delta, reasoning.available, thinking.delta, message.interim
- StreamDeltaPayload fields: text (str), rendered (str | None), verbose (bool | None)
- TurnStatus WireEnum values: complete, error, interrupted
- ErrorSurface payload fields: layer, code, retryable, provider, model, resets_at
- PersistedTurn fields: row_ids (list[int]), complete (bool), user_row_id, final_assistant_row_id
- MessageCompletePayload fields include text, usage, status, reasoning, warning, response_previewed, response_transformed

## Concepts
- event contract
- payload schemas
- turn streaming
- WireEnum

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 5 · Confidence: 1_
