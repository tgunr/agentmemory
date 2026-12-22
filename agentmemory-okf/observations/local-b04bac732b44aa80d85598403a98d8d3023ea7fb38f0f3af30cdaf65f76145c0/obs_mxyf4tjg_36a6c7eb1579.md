---
type: CommandRun
title: Investigated restart request mechanism in gateway codebase
description: grep for _restart_requested across gateway Python files
resource: agentmemory://observation/obs_mxyf4tjg_36a6c7eb1579
tags: ["restart mechanism", "_restart_requested flag", "request_restart function", "commandrun"]
timestamp: 2026-12-22T08:04:56.332684+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command investigated the restart request mechanism in the Hermes agent gateway. It found that _restart_requested is a boolean flag on the runner object, set to True via request_restart() in restart_when_idle.py, and used at run.py:3385-3389 to distinguish between restart and shutdown actions when the gateway is busy.

## Facts
- Command searched /home/davec/.hermes/hermes-agent/gateway/*.py for _restart_requested and request_restart references
- _restart_requested: bool = False declared at run.py:3099
- request_restart() defined in restart_when_idle.py:250, sets runner._restart_requested = True at line 254
- run_shutdown.py:1475 defines request_restart method delegating to restart_when_idle.request_restart
- Flag controls restart vs shutdown decision at run.py:3385-3389
- Command completed successfully (exit_code 0, no error, 189ms duration)

## Concepts
- restart mechanism
- _restart_requested flag
- request_restart function

## Files
- `/home/davec/.hermes/hermes-agent/gateway/run.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_shutdown.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_bootstrap.py`
- `/home/davec/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
