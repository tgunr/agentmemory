---
type: FileRead
title: Read api_server_runs.py sections: conversation history resolution and run admission
description: gateway/platforms/api_server_runs.py lines 560-640 and 740-900
resource: agentmemory://observation/obs_mxuchrgj_4197c7d250f2
tags: ["conversation history resolution", "chained session", "idempotency replay", "run admission", "contextvars capture", "fileread"]
timestamp: 2026-12-19T11:39:56.611337+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

Inspected two regions of api_server_runs.py to understand conversation-history resolution for chained sessions and the run admission/replay flow. The chained resolver handles deleted-chain generation advancement, retryable store verdicts, and returns a walked_from marker; admission helpers produce 202 responses with idempotency replay headers or 409 conflicts.

## Facts
- File: /home/davec/.hermes/hermes-agent/gateway/platforms/api_server_runs.py
- _resolve_conversation_history flattens multi-part content blocks to text and builds conversation_history from raw_input[:-1] when no history exists
- _resolve_chained_history wraps _resolve_conversation_history via api_server_drain.drain_gate(self).to_thread off the event loop
- _resolve_chained_history imports continued_session from gateway.platforms.api_server_authority_runs
- A deleted chain moves to its next generation; an explicit body session_id still wins in the caller
- A store that cannot answer yields the retryable store verdict (continued_session)
- _resolve_chained_history returns history, instructions, stored_session_id, error, and walked_from (chain_root when session moved past it)
- _accepted_response returns 202 with run_id/status/replayed; sets Idempotency-Replayed header on replay and X-Hermes-Session-Key when gateway_session_key present
- _replay_or_conflict returns 409 on fingerprint conflict (idempotency_key_conflict), else 202 replay of already-admitted run
- _RunLaunch dataclass holds state for an admitted run's background task, capturing contextvars because the task outlives the request

## Concepts
- conversation history resolution
- chained session
- idempotency replay
- run admission
- contextvars capture

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 4 · Confidence: 1_
