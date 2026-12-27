---
type: FileRead
title: Read TUI gateway message.complete event contract
description: Inspected events.py lines 137-205 for turn status and completion payload definitions
resource: agentmemory://observation/obs_mun335ku_e5ee602fe255
tags: ["TUI gateway event contract", "Pydantic models", "WireEnum", "message.complete event", "turn status", "persisted turn rows", "fileread"]
timestamp: 2026-09-29T19:43:08.283601+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Inspected events.py lines 137-205 to map the TUI gateway wire contract for turn completion and message completion. The file defines TurnStatus and several Pydantic payloads, most notably MessageCompletePayload and its persisted-turn tracking, used to emit terminal turn events. This establishes the schema the gateway uses to report final text, usage, and outcome.

## Facts
- TurnStatus is a WireEnum with values complete, error, and interrupted, mapping prompt_turn._result_status.
- ErrorSurface is an advisory Payload with layer, code, and retryable plus optional provider, model, resets_at (epoch seconds when the provider limit lifts), and extra fields allowed.
- BillingBlock carries provider, provider_label, model, billing_url, is_nous, message, and optional unverified.
- PersistedTurn stores row_ids list[int], complete bool, and optional user_row_id and final_assistant_row_id; complete only permits retiring the local turn when the original turn boundary, every row, and final body are accounted for, and stays false for compaction, redirects, and partial writes.
- MessageCompletePayload fields include text (str|JsonValue default ""), usage, status, reasoning, warning, response_previewed, response_transformed, billing, failure_reason, rendered, error, recoverable, error_surface, partial, and persisted_turn.
- The payload is registered as event("message.complete", MessageCompletePayload, doc="The turn ended: final text, usage and outcome.").

## Concepts
- TUI gateway event contract
- Pydantic models
- WireEnum
- message.complete event
- turn status
- persisted turn rows

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 3 · Confidence: 1_
