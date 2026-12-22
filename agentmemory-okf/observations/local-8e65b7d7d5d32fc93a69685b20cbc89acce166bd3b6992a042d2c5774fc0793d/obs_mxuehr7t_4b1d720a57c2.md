---
type: CommandRun
title: All 11 Hermes E2E matrix tests pass against mock server
description: Ran node tools/e2e-matrix.js with MOCK_HERMES_URL=http://127.0.0.1:8643 in workspace t_cfb53eb2
resource: agentmemory://observation/obs_mxuehr7t_4b1d720a57c2
tags: ["E2E testing", "Hermes API integration", "Idempotency-Key retry", "mock server", "commandrun"]
timestamp: 2026-12-19T12:35:55.529642+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

Ran the Hermes e2e-matrix.js test suite against a local mock server. All 11 cases passed with exit code 0, validating request contract, idempotency retry behavior, error handling for 401/timeout/unavailable endpoints, and header propagation including X-Hermes-Session-Key.

## Facts
- Command: cd /home/davec/.hermes/kanban/workspaces/t_cfb53eb2 && MOCK_HERMES_URL=http://127.0.0.1:8643 node tools/e2e-matrix.js
- 11/11 E2E cases passed, exit_code=0, duration 1876 ms
- Tests cover: selected text POST payload, clipboard text, empty clipboard error, 100 KB selection in one request, unavailable endpoint unreachable, bad token 401 no retry, timeout one attempt no retry, 429 retry with same Idempotency-Key, three invocations with distinct keys, ask mode reply, conversation as X-Hermes-Session-Key
- Mock server at http://127.0.0.1:8643; workspace t_cfb53eb2

## Concepts
- E2E testing
- Hermes API integration
- Idempotency-Key retry
- mock server

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/e2e-matrix.js`

_Importance: 5 · Confidence: 1_
