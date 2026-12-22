---
type: CommandRun
title: Grep for restart patterns in gateway API files
description: Terminal command searched run_api.py for restart logic and listed API files
resource: agentmemory://observation/obs_mxyf71gw_06069be4a213
tags: ["restart wait logic", "gateway drain control", "HTTP admission control", "gateway drenado de conexiones", "commandrun"]
timestamp: 2026-12-22T08:06:39.920168+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes gateway code for restart-related logic, revealing that run_api.py implements HTTP admission control during restart waits by importing restart_wait_read, restart_wait_open, and restart_wait_socket_ticket from gateway.drain_control. The search also confirmed the existence of four API-related files in the gateway directory. This matters because it documents how the gateway manages connection draining and socket ticket admission during service restarts.

## Facts
- Command searched for "restart" in run_api.py and run_http*.py, then listed gateway files matching "api"
- run_api.py lines 452-454 define _restart_wait_read importing restart_wait_read from gateway.drain_control
- run_api.py lines 500-511 define _restart_wait_socket_ticket importing restart_wait_open and restart_wait_socket_ticket
- Multiple run_api.py lines (576, 578, 601, 605, 609, 627, 633, 657, 660-661) implement restart-wait admission logic for HTTP scopes
- Gateway directory contains: run_api.py, session_api_media.py, session_api.py, session_api_turn.py
- Command completed successfully with exit_code 0 and duration 257ms

## Concepts
- restart wait logic
- gateway drain control
- HTTP admission control
- gateway drenado de conexiones

## Files
- `/home/davec/.hermes/hermes-agent/gateway/run_api.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_api.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_api_media.py`
- `/home/davec/.hermes/hermes-agent/gateway/session_api_turn.py`

_Importance: 5 · Confidence: 1_
