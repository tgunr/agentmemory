---
type: CommandRun
title: Smoke test run reports 16 failures in Hermes kanban workspace
description: node tools/smoke-test.js in t_910c8483 workspace
resource: agentmemory://observation/obs_mxudpzja_810fe12626c0
tags: ["smoke testing", "Node.js require is not defined", "test automation", "commandrun"]
timestamp: 2026-12-19T12:14:19.942130+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A smoke test suite was executed in the Hermes kanban workspace at /home/davec/.hermes/kanban/workspaces/t_910c8483. The run produced 15 passing and 16 failing checks, with the root cause appearing to be a ReferenceError that require is not defined when evaluating test entries at smoke-test.js line 128. Several feature tests for ask mode and conversation headers failed, and live mock tests were skipped because MOCK_HERMES_URL was not configured.

## Facts
- Command: cd /home/davec/.hermes/kanban/workspaces/t_910c8483 && node tools/smoke-test.js 2>&1 | tail -30
- Result: 15 checks passed, 16 failed
- Primary error: ReferenceError: require is not defined at smoke-test.js:128:21
- Failing tests include: ask mode reply in bar, ask mode with replyDisplay=copy, empty reply reports it, conversation key header
- Live mock tests skipped: MOCK_HERMES_URL not set
- Exit code: 0, error: null
- Task ID: f52d0758-1a55-42b6-b0c8-c774d9f69415

## Concepts
- smoke testing
- Node.js require is not defined
- test automation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
