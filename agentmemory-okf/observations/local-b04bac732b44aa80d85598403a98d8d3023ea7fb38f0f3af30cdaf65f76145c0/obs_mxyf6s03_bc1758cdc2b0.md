---
type: CommandRun
title: Grep for restart_wait references in gateway code
description: Searched Hermes agent gateway Python files for restart-related patterns
resource: agentmemory://observation/obs_mxyf6s03_bc1758cdc2b0
tags: ["restart_wait", "drain control", "gateway API", "socket ticket", "commandrun"]
timestamp: 2026-12-22T08:06:27.651609+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A grep command was executed to locate all restart_wait references across the Hermes agent gateway codebase. The search revealed a coordinated mechanism spanning run.py, control_socket.py, drain_control.py, and run_api.py that manages restart waiting behavior, including parameter validation, drain state checks, and socket ticket admission for /api/webapp/socket-ticket.

## Facts
- Command searched run.py, control_socket.py, drain_control.py, run_api.py for restart_wait patterns
- run.py line 3385 returns "restart" if _restart_requested else "shutdown"
- control_socket.py validates restart_wait param and checks params.get("restart_wait", "refuse") != "refuse"
- drain_control.py defines RESTART_WAIT_REASON, open_restart_wait, restart_wait_open, restart_wait_read, restart_wait_socket_ticket
- run_api.py has _restart_wait_read and _restart_wait_socket_ticket handlers with /api/webapp/socket-ticket endpoint logic

## Concepts
- restart_wait
- drain control
- gateway API
- socket ticket

## Files
- `/home/davec/.hermes/hermes-agent/gateway/run.py`
- `/home/davec/.hermes/hermes-agent/gateway/control_socket.py`
- `/home/davec/.hermes/hermes-agent/gateway/drain_control.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_api.py`

_Importance: 5 · Confidence: 1_
