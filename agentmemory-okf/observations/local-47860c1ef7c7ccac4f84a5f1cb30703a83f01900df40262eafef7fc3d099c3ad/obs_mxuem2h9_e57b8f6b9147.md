---
type: CommandRun
title: Mock Hermes smoke tests pass: 37 checks, 0 failures
description: Terminal command run in kanban workspace t_73196033
resource: agentmemory://observation/obs_mxuem2h9_e57b8f6b9147
tags: ["smoke testing", "mock endpoint", "HTTP status codes", "connection refused", "commandrun"]
timestamp: 2026-12-19T12:39:16.749984+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A terminal smoke test was run against the mock Hermes endpoint at http://127.0.0.1:8643 from the kanban workspace. All 37 checks passed with zero failures, confirming the mock correctly surfaces 500 server messages and detects connection refused as unreachable. The command completed successfully with exit code 0 in 625ms.

## Facts
- Executed: cd /home/davec/.hermes/kanban/workspaces/t_73196033 && MOCK_HERMES_URL=http://127.0.0.1:8643 node tools/smoke-test.js
- Result: 37 checks passed, 0 failed; exit code 0
- Verified mock endpoint returns 500 server message and reports connection refused as unreachable
- Command duration 625ms, status ok, no error
- Task ID: 95b237b5-d313-4eeb-abc6-383bc93ac0d7

## Concepts
- smoke testing
- mock endpoint
- HTTP status codes
- connection refused

## Files
- `/home/davec/.hermes/kanban/workspaces/t_73196033/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
