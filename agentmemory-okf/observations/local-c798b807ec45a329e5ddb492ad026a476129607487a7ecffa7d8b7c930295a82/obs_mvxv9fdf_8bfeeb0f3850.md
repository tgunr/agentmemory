---
type: CommandRun
title: Query Hermes gateway for active agent work
description: Python script probed the gateway Unix socket and reported one active chat agent
resource: agentmemory://observation/obs_mvxv9fdf_8bfeeb0f3850
tags: ["Unix domain socket", "JSON newline-delimited protocol", "gateway active-work query", "Python socket client", "commandrun"]
timestamp: 2026-11-01T13:29:14.255916+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 2
confidence: 1
---
# Summary

The code executed a client against the Hermes gateway to inspect running work. It found a single active chat agent in the current session, confirming the environment is busy with an active task.

## Facts
- Script connected via Unix domain socket to /Users/davec/.hermes/gateway.sock and sent JSON {"verb":"active-work","id":1} newline-delimited.
- Response returned status success with ok true and protocol 1.
- active_agents was 1; the active work was a chat session with pid 24526, elapsed_s 2070.2, model kilo-auto/efficient, current_tool execute_code, idle_s 0.0.
- Session ID: agent:main:local:dm:local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82

## Concepts
- Unix domain socket
- JSON newline-delimited protocol
- gateway active-work query
- Python socket client

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 2 · Confidence: 1_
