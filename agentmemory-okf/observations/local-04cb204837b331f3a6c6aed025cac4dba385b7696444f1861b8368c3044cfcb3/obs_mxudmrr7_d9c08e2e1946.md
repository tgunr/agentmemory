---
type: CommandRun
title: Smoke test reveals ESM/CJS interop failure in PopClip entry
description: node tools/smoke-test.js in Hermes kanban workspace t_910c8483
resource: agentmemory://observation/obs_mxudmrr7_d9c08e2e1946
tags: ["ESM/CJS interop", "top-level await", "ERR_REQUIRE_ASYNC_MODULE", "PopClip extension", "smoke test", "commandrun"]
timestamp: 2026-12-19T12:11:49.891570+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke test suite executed successfully but two PopClip entry-point integration tests failed because smoke-test.js uses require() to load Hermes.popclipext/hermes.js, which is an ESM module with top-level await. Node.js rejects this interop pattern, blocking entry validation while unit-level request and validation tests continue passing.

## Facts
- 15 tests PASS covering buildSendRequest, buildAskRequest, sendRequest, resolveTimeoutMs, normalizeText, readAskReply, validateEndpoint
- 2 tests FAIL: entry selection POST /v1/runs and clipboard-only invocation
- Failure: ERR_REQUIRE_ASYNC_MODULE requiring Hermes.popclipext/hermes.js from smoke-test.js
- Cause: hermes.js is ESM with top-level await; cannot be require()'d from CommonJS
- Task ID: f52d0758-1a55-42b6-b0c8-c774d9f69415; duration: 522ms; exit code: 0

## Concepts
- ESM/CJS interop
- top-level await
- ERR_REQUIRE_ASYNC_MODULE
- PopClip extension
- smoke test

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js`

_Importance: 5 · Confidence: 1_
