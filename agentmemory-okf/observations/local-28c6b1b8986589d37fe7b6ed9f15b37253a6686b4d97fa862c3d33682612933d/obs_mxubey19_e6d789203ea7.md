---
type: CommandRun
title: Inspected POST /v1/runs handler in api_server_runs.py
description: Terminal grep located the run-start handler around lines 805-829
resource: agentmemory://observation/obs_mxubey19_e6d789203ea7
tags: ["API gateway", "agent run creation", "Idempotency-Key validation", "gateway session key", "room dispatch normalization", "JSON request validation", "commandrun"]
timestamp: 2026-12-19T11:09:45.549399+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

A terminal command searched the gateway platform API server for the _handle_runs function. The output shows the POST /v1/runs handler performing session key parsing, JSON validation, room dispatch normalization, and Idempotency-Key checks before starting an agent run. This helps map the request pipeline and error responses for run creation.

## Facts
- The terminal command ran grep for "async def _handle_runs" in ~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py; output started at line 805.
- The handler is documented as POST /v1/runs, which starts an agent run and returns run_id immediately.
- It calls _parse_session_key_header on the request and returns key_err when key parsing returns an error.
- It reads the JSON body, returns an OpenAI-style Invalid JSON error with status 400 on parse failure, and calls _normalize_room_dispatch, returning room_error when normalization fails.
- It extracts hosted_room_dispatch and _room_execution_policy from the body when present and handles non-dict values as None.
- It validates the Idempotency-Key header as 1-255 visible ASCII characters, returning _json_error with code invalid_idempotency_key and status 400 if invalid.
- It computes idempotency_scope and idempotency_fingerprint via _run_idempotency_identity with self, request, body, gateway_session_key, and idempotency_key, then assigns body.get("input") to raw_input.

## Concepts
- API gateway
- agent run creation
- Idempotency-Key validation
- gateway session key
- room dispatch normalization
- JSON request validation

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 2 · Confidence: 1_
