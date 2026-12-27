---
type: CommandRun
title: Smoke test: 36 passed, 1 failed
description: 429 retry test reports "Hermes: not found: Not found"
resource: agentmemory://observation/obs_mxudxd9s_9190e6c14ea3
tags: ["smoke test", "HTTP 429 retry", "Hermes client", "commandrun"]
timestamp: 2026-12-19T12:20:04.336747+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke test completed with one failing live retry case. The 429-then-success scenario did not retry successfully and instead surfaced a Hermes "not found" error, while all other 36 checks passed.

## Facts
- Command ran tools/smoke-test.js with MOCK_HERMES_URL=http://127.0.0.1:8643
- 36 checks passed and 1 check failed
- Failed check: "live: 429 then success retries once with the same key"
- Failure output: "Hermes: not found: Not found"
- Command exit code was 0 despite the failed check

## Concepts
- smoke test
- HTTP 429 retry
- Hermes client

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
