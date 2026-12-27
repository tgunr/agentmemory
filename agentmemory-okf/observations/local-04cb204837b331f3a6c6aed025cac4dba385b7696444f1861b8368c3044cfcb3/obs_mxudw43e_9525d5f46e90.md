---
type: FileRead
title: Inspect live mock layer in smoke-test.js
description: tools/smoke-test.js live mock endpoint tests
resource: agentmemory://observation/obs_mxudw43e_9525d5f46e90
tags: ["smoke test", "mock Hermes endpoint", "idempotency key", "settings error mapping", "fileread"]
timestamp: 2026-12-19T12:19:05.786700+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

Read the live mock layer section of the smoke test to understand how integration tests exercise the Hermes send path against a mock endpoint, including expected 202/run_id responses and 401-to-settings-error mapping.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js, lines 501-556
- Live mock tests activate when MOCK_HERMES_URL env var is set; otherwise skipped
- Test 1 sends via lib.buildSendRequest and lib.sendRequest against mock, expects status 202 and run_id, verifies body {input:"live text"}, authorization "Bearer mock-key", idempotency key "live-1"
- Test 2 verifies a 401 from mock maps to a settingsError
- Transport wraps fetch, throws httpError on status >= 400

## Concepts
- smoke test
- mock Hermes endpoint
- idempotency key
- settings error mapping

## Files
- `tools/smoke-test.js`

_Importance: 3 · Confidence: 1_
