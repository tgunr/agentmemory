---
type: CommandRun
title: Remote e2e and smoke tests for Hermes PopClip extension all pass
description: SSH to pro.local, ran validation, mock Hermes server, e2e-matrix.js, and smoke-test.js
resource: agentmemory://observation/obs_mxueid76_ba487bc7c0ef
tags: ["E2E testing", "Hermes PopClip extension", "mock API server", "idempotency key", "smoke testing", "commandrun"]
timestamp: 2026-12-19T12:36:24.018143+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command executed over SSH validated the Hermes PopClip extension configuration, launched a mock Hermes API server, and ran both the e2e matrix and smoke test suites. All 11 E2E cases and all 37 smoke checks passed with exit code 0, confirming request building, auth, idempotency, retries, error handling, clipboard/selection behavior, and live mock endpoint interactions work as expected.

## Facts
- Task ID: 7df0dabc-304a-4671-8af9-f55040d946ca
- Duration: 3844 ms, status ok, no error
- Command ran on pro.local in /tmp/popclip-e2e-t_cfb53eb2
- Started mock_hermes.py on port 8643 with MOCK_API_KEY=mock-key
- 11/11 E2E cases passed; e2e_exit=0
- 37 checks passed, 0 failed; smoke_exit=0
- Config.plist schema validated; Hermes action maps to hermes.js
- Covered: idempotency keys, 429 retry, 401 settings error, timeout, 503/500, network unreachable, clipboard fallback, conversation X-Hermes-Session-Key, ask mode replyDisplay

## Concepts
- E2E testing
- Hermes PopClip extension
- mock API server
- idempotency key
- smoke testing

## Files
- `tools/validate-config.py`
- `tools/mock_hermes.py`
- `tools/e2e-matrix.js`
- `tools/smoke-test.js`
- `Hermes.popclipext/Config.plist`

_Importance: 5 · Confidence: 1_
