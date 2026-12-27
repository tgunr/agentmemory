---
type: CommandRun
title: Started mock Hermes server in background
description: Terminal command launched mock_hermes.py on port 8643
resource: agentmemory://observation/obs_mxuelx2f_70ec9ed37c9d
tags: ["terminal command", "background process", "mock server", "Hermes API", "commandrun"]
timestamp: 2026-12-19T12:39:09.735714+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

A background terminal command was executed to start a mock Hermes API server on port 8643 with a mock API key in the kanban workspace directory. The process (PID 3594609) started successfully, but because notify_on_complete was not set, it runs silently and the system will not report when it exits.

## Facts
- Command: MOCK_API_KEY=mock-key python3 tools/mock_hermes.py 8643
- Workdir: /home/davec/.hermes/kanban/workspaces/t_73196033
- Process started: PID 3594609, session_id proc_e67000e65b70
- Status: ok, exit_code 0, background=true
- Hint warns process runs silently without notify_on_complete=true

## Concepts
- terminal command
- background process
- mock server
- Hermes API

## Files
- `tools/mock_hermes.py`

_Importance: 5 · Confidence: 1_
