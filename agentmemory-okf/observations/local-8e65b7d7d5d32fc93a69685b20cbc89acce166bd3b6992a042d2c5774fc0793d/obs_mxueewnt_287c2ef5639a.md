---
type: CommandRun
title: Hermes PopClip smoke tests pass with and without mock API
description: Config validation and 31 smoke checks executed in workspace t_cfb53eb2
resource: agentmemory://observation/obs_mxueewnt_287c2ef5639a
tags: ["Hermes PopClip extension", "smoke tests", "mock API server", "configuration validation", "idempotency", "retry logic", "commandrun"]
timestamp: 2026-12-19T12:33:42.617843+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command validated the Hermes PopClip extension configuration schema and executed 31 smoke tests twice—once without a mock API and once against a mock Hermes server running on port 8643. All checks passed with zero failures, covering request building, idempotency, retry logic for 429/503, error handling for 401/500/network/timeout, entry behaviors (selection, clipboard, whitespace, API key validation), and mock-server integration.

## Facts
- Ran python3 tools/validate-config.py; Hermes.popclipext/Config.plist parses and matches expected schema
- Schema options: advancedHeading, apiKey, behaviorHeading, clipboardFallback, connectionHeading, conversation, endpoint, mode, model, provider, replyDisplay, stripWhitespace, timeoutSeconds
- Action mapped: Hermes -> hermes.js
- Ran node tools/smoke-test.js without mock: 31 checks passed, 0 failed
- Started mock Hermes server on port 8643 via MOCK_API_KEY=mock-key python3 tools/mock_hermes.py
- Ran smoke tests against MOCK_HERMES_URL=http://127.0.0.1:8643: all checks passed
- Tests cover buildSendRequest, buildAskRequest, redactedSummary, sendRequest retries (429, 503), error handling (401, 500, network, timeout), resolveTimeoutMs, normalizeText, readAskReply, validateEndpoint ATS rules, entry behaviors, and X-Hermes-Session-Key header
- Live mock tests skipped when MOCK_HERMES_URL not set

## Concepts
- Hermes PopClip extension
- smoke tests
- mock API server
- configuration validation
- idempotency
- retry logic

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/validate-config.py`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/smoke-test.js`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools/mock_hermes.py`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/Hermes.popclipext/Config.plist`

_Importance: 5 · Confidence: 1_
