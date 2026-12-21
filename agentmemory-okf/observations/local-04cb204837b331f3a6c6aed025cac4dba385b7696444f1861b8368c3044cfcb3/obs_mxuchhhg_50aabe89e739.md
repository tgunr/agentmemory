---
type: Search
title: Grep idempotency and session patterns in api_server_runs.py
description: Searched for idempotency, session keys, and error patterns in Hermes gateway API server
resource: agentmemory://observation/obs_mxuchhhg_50aabe89e739
tags: ["Idempotency-Key validation", "X-Hermes-Session-Key", "Idempotency-Replayed header", "OpenAI-compatible API error responses", "search"]
timestamp: 2026-12-19T11:39:43.684824+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A terminal grep searched api_server_runs.py for idempotency, session key, rate limit, and error-related patterns. Results confirm the file implements Idempotency-Key validation, Idempotency-Replayed replay detection, X-Hermes-Session-Key header handling, and OpenAI-style JSON error responses including Missing 'input' field. This establishes the idempotency and session routing behavior used by the Hermes gateway API.

## Facts
- Command ran in /tmp, grepping /home/davec/.hermes/hermes-agent/gateway/platforms/api_server_runs.py
- Matched lines include: 588-591 (202 admission response with Idempotency-Replayed header and X-Hermes-Session-Key), 600 (Idempotency-Key already used with different payload), 758 (Missing 'input' field 400 error), 823-826 (Idempotency-Key header parsing and 1-255 visible ASCII validation)
- Session id precedence: body session_id > response chain > X-Hermes-Session-Key (line 866)
- Exit code 0, no errors, output returned as JSON string

## Concepts
- Idempotency-Key validation
- X-Hermes-Session-Key
- Idempotency-Replayed header
- OpenAI-compatible API error responses

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 5 · Confidence: 1_
