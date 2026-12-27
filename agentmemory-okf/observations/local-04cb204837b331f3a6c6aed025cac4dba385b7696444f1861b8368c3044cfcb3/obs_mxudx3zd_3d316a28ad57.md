---
type: file_edit
title: Add live mock layer tests against mock Hermes endpoint
description: Tests exercise real send/ask code paths via fetch transport to MOCK_HERMES_URL
resource: agentmemory://observation/obs_mxudx3zd_3d316a28ad57
tags: ["live integration testing", "mock Hermes endpoint", "fetch transport adapter", "retry on 429", "error mapping", "file_edit"]
timestamp: 2026-12-19T12:19:52.297255+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 6
confidence: 1
---
# Summary

A file edit appended a live mock test layer that drives the real Hermes client code through a fetch-based transport against a configurable mock endpoint. The tests validate send, ask, error mapping (401/500), and retry behavior (429), ensuring the production code path is exercised rather than mocked internals.

## Facts
- Added a "live mock layer" gated on process.env.MOCK_HERMES_URL
- Created fetchTransport, an axios-like fetch adapter returning {status, data, headers}
- Tests cover: successful send (202 with run_id, verifies body/auth/idempotency key), successful ask (200 with reply content and finishReason), 401 mapping to settings error mentioning API key
- Tests cover: 429-then-success retry once with same key using a custom transport that swaps URL on second call
- Tests cover: 500 surfacing server message (truncated in output)
- Uses lib.buildSendRequest, lib.buildAskRequest, lib.sendRequest, lib.readAskReply

## Concepts
- live integration testing
- mock Hermes endpoint
- fetch transport adapter
- retry on 429
- error mapping

## Files
- `(file path not shown in observation)`

_Importance: 6 · Confidence: 1_
