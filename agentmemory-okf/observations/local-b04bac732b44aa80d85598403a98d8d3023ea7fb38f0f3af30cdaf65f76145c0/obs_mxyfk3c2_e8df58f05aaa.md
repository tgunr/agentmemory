---
type: CommandRun
title: Pause Hermes gateway via Unix socket for update
description: Terminal command sent a pause-for-update request to ~/.hermes/gateway.sock and received a success response
resource: agentmemory://observation/obs_mxyfk3c2_e8df58f05aaa
tags: ["Hermes gateway", "Unix domain socket", "pause-for-update protocol", "drain timeout", "heredoc script execution approval", "commandrun"]
timestamp: 2026-12-22T08:16:48.866148+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command paused the Hermes gateway so an update could proceed, confirming it would drain active sessions over 180 seconds. This matters because it coordinated stopping the gateway while a long-running chat session was still active.

## Facts
- Command ran via python3 heredoc using AF_UNIX socket connection to ~/.hermes/gateway.sock
- Sent JSON {"verb":"pause-for-update","params":{}} and received {"ok": true, "protocol": 1}
- Response indicated pausing: true, already_stopping: false, adopted_existing: false, pid: 493143, drain_timeout: 180.0, force: false
- waiting_on listed one chat session agent:main:local:dm:local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0 with pid 493143, elapsed_s 972.1, model subquadratic/subq-savant-1.5, current_tool terminal, idle_s 0.3
- Command exit_code 0; it was flagged for script execution via heredoc and auto-approved by a previously saved 'always' approval

## Concepts
- Hermes gateway
- Unix domain socket
- pause-for-update protocol
- drain timeout
- heredoc script execution approval

## Files
- `~/.hermes/gateway.sock`

_Importance: 5 · Confidence: 1_
