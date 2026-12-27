---
type: CommandRun
title: Smoke test failures: missing module and undefined data access
description: node tools/smoke-test.js in kanban workspace t_910c8483
resource: agentmemory://observation/obs_mxudrbru_2e966a642b76
tags: ["smoke test", "module resolution", "undefined data access", "commandrun"]
timestamp: 2026-12-19T12:15:22.458169+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A smoke test run surfaced multiple failures. One failure is a missing module './lib/hermes-client.js', indicating a broken or moved dependency. Three tests fail because an object expected to have a 'data' property is undefined, suggesting the test setup or request mock is not returning the expected response shape.

## Facts
- Command ran in /home/davec/.hermes/kanban/workspaces/t_910c8483
- Test "entry: selection sends POST /v1/runs and shows success" fails with Error: Cannot find module './lib/hermes-client.js'
- Tests "entry: selection wins over the clipboard" and "entry: whitespace is trimmed before sending" fail with "Cannot read properties of undefined (reading 'data')"
- Test "entry: no selection, fallback off -> error, no request" also failed (truncated)
- Exit code 0 (grep/head pipeline succeeded)

## Concepts
- smoke test
- module resolution
- undefined data access

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
