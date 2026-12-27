---
type: CommandRun
title: Smoke test passes all 12 cases
description: node tools/smoke-test.js in t_910c8483 workspace
resource: agentmemory://observation/obs_mxudqv9c_71cc3e47bd52
tags: ["smoke testing", "idempotency key", "retry logic", "request redaction", "commandrun"]
timestamp: 2026-12-19T12:15:01.056794+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

Ran the smoke test suite for the kanban workspace task. All 12 tests passed covering request building, redaction, retry behavior, error handling, and timeout resolution, confirming the implementation meets expected behavior.

## Facts
- Command: node tools/smoke-test.js in /home/davec/.hermes/kanban/workspaces/t_910c8483
- Exit code 0, duration 558ms, no errors
- All 12 test cases pass: buildSendRequest (URL, auth, idempotency, conversation), model/provider only together, buildAskRequest (chat/completions shape), redactedSummary never contains key or text
- sendRequest scenarios pass: 202 resolves, 429 retries once with same Idempotency-Key, 503 retries once then surfaces message, 401 is settings error not retried, 500 not retried keeps text intact, network error says unreachable, timeout reported not retried
- resolveTimeoutMs: mode defaults and explicit value pass

## Concepts
- smoke testing
- idempotency key
- retry logic
- request redaction

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
