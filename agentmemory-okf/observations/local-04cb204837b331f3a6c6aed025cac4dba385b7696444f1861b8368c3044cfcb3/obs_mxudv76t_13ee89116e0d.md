---
type: CommandRun
title: Mock Hermes smoke test passed all 33 checks
description: Ran mock Hermes server on port 8643 and executed smoke-test.js against it
resource: agentmemory://observation/obs_mxudv76t_13ee89116e0d
tags: ["smoke test", "mock server", "integration testing", "commandrun"]
timestamp: 2026-12-19T12:18:23.141393+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 6
confidence: 1
---
# Summary

A mock Hermes server was launched on port 8643 and the smoke test suite was executed against it. All 33 checks passed with zero failures, covering both entry-mode behavior and live HTTP interactions including authentication error handling.

## Facts
- Mock Hermes server started on port 8643 with MOCK_API_KEY=mock-key via tools/mock_hermes.py
- Health check at http://127.0.0.1:8643/health returned {"status":"ok"}
- Smoke test ran via MOCK_HERMES_URL=http://127.0.0.1:8643 node tools/smoke-test.js
- 33 checks passed, 0 failed
- Verified: ask mode with empty reply reports it; conversation key sent as X-Hermes-Session-Key; live send against mock endpoint; 401 from mock maps to settings error

## Concepts
- smoke test
- mock server
- integration testing

## Files
- `tools/mock_hermes.py`
- `tools/smoke-test.js`

_Importance: 6 · Confidence: 1_
