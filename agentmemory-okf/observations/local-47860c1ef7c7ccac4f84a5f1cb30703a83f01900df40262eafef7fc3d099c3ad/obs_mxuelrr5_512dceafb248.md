---
type: CommandRun
title: Terminal command rejected for backgrounding with '&'
description: Mock Hermes smoke test setup failed due to foreground backgrounding restriction
resource: agentmemory://observation/obs_mxuelrr5_512dceafb248
tags: ["terminal command backgrounding restriction", "mock server smoke testing", "process PID file management", "commandrun"]
timestamp: 2026-12-19T12:39:02.849823+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A terminal command was rejected because it used '&' to background the mock_hermes.py process. The system requires background jobs to be launched via terminal(command="...", background=true) with notify_on_complete=true, followed by health checks and tests in subsequent calls. The smoke test setup did not execute.

## Facts
- Tool: terminal, task_id: 95b237b5-d313-4eeb-abc6-383bc93ac0d7, duration: 466ms
- Status: error, exit_code: -1
- Error: Foreground command uses '&' backgrounding. Re-send WITHOUT the '&' as terminal(command="<cmd>", background=true) — add notify_on_complete=true for bounded jobs — then run health checks and tests in follow-up terminal calls.
- Workspace: /home/davec/.hermes/kanban/workspaces/t_73196033
- Command attempted to background mock_hermes.py on port 8643 with '&', then run smoke-test.js against http://127.0.0.1:8643
- Intended log/pid files: /tmp/mock-hermes.log, /tmp/mock-hermes.pid

## Concepts
- terminal command backgrounding restriction
- mock server smoke testing
- process PID file management

## Files
- `/home/davec/.hermes/kanban/workspaces/t_73196033`
- `tools/mock_hermes.py`
- `tools/smoke-test.js`
- `/tmp/mock-hermes.log`
- `/tmp/mock-hermes.pid`

_Importance: 5 · Confidence: 1_
