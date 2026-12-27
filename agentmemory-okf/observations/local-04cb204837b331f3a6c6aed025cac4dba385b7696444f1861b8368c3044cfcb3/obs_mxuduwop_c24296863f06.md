---
type: CommandRun
title: Smoke test run: 31 passed, 0 failed
description: node tools/smoke-test.js in kanban workspace t_910c8483
resource: agentmemory://observation/obs_mxuduwop_c24296863f06
tags: ["smoke test", "retry logic", "integration testing", "commandrun"]
timestamp: 2026-12-19T12:18:09.529112+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

Full smoke test suite ran successfully with 31 checks passing and zero failures. Tests validated request handling, retry logic, error classification, entry flows, and ask-mode behavior. Live mock tests were skipped because MOCK_HERMES_URL was not set.

## Facts
- 31 checks passed, 0 failed, exit code 0
- Live mock tests skipped (MOCK_HERMES_URL not set)
- Coverage includes sendRequest retries/errors/timeouts, entry scenarios, ask mode, endpoint validation

## Concepts
- smoke test
- retry logic
- integration testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
