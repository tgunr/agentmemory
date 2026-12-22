---
type: CommandRun
title: E2E matrix run against mock Hermes server: 9/11 pass
description: Ran tools/e2e-matrix.js with MOCK_HERMES_URL=http://127.0.0.1:8643; health returned 200
resource: agentmemory://observation/obs_mxueh10o_9458cc75d1aa
tags: ["E2E testing", "mock server", "Idempotency-Key", "X-Hermes-Session-Key", "429 retry", "401 handling", "truncation bug", "commandrun"]
timestamp: 2026-12-19T12:35:21.576859+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

The E2E matrix suite was executed against a local mock Hermes server and verified most client behaviors including retry, idempotency keys, and error surfacing. Two failures need attention: a one-byte truncation on large selections and incorrect handling of a 401 bad-token case.

## Facts
- Test suite exited 1 with 9/11 E2E cases passing
- FAIL: 100 KB selection sent as 99999 instead of 100000, indicating an off-by-one/truncation by one byte
- FAIL: bad token did not yield the expected 401 settings error with no retry; actual output referenced a settings error for the UI
- PASS: selected text sends one POST /v1/runs with the contract payload
- PASS: no selection with clipboard content sends clipboard text; empty clipboard shows error and sends nothing
- PASS: unavailable endpoint reports unreachable and keeps text; timeout reported after one attempt without retry
- PASS: 429 retries once with the same Idempotency-Key; three invocations produce three requests with distinct keys
- PASS: ask mode returns mock reply to the bar; conversation option sent as X-Hermes-Session-Key

## Concepts
- E2E testing
- mock server
- Idempotency-Key
- X-Hermes-Session-Key
- 429 retry
- 401 handling
- truncation bug

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/e2e-matrix.js`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2`

_Importance: 5 · Confidence: 1_
