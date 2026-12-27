---
type: CommandRun
title: Smoke test run in kanban workspace t_910c8483
description: 15 checks passed, 16 failed; MODULE_NOT_FOUND and undefined headers among failures
resource: agentmemory://observation/obs_mxudqlx9_86766b57c06c
tags: ["smoke test", "module resolution", "ask mode replyDisplay", "session key header", "commandrun"]
timestamp: 2026-12-19T12:14:48.957459+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke test suite for the workspace ran 31 checks with roughly half failing. Failures span module resolution, ask-mode reply handling, and session-key header propagation, indicating regressions in entry interaction and request plumbing rather than a single isolated issue.

## Facts
- Command executed: cd /home/davec/.hermes/kanban/workspaces/t_910c8483 && node tools/smoke-test.js
- Result: 15 checks passed, 16 failed, exit code 0
- Failure: MODULE_NOT_FOUND during module require in smoke-test.js eval entry
- Failure: entry ask mode with replyDisplay=copy copies but does not paste (expected ['copy me'], got [])
- Failure: entry ask mode with empty reply reports it
- Failure: conversation key sent as X-Hermes-Session-Key throws "Cannot read properties of undefined (reading 'headers')"
- Live mock tests skipped (MOCK_HERMES_URL not set)

## Concepts
- smoke test
- module resolution
- ask mode replyDisplay
- session key header

## Files
- `tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
