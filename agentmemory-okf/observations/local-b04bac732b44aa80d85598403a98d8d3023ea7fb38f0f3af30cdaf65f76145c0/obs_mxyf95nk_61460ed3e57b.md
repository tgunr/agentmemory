---
type: FileRead
title: Read gateway run_bootstrap.py drain/restart handler
description: Lines 360-409 of run_bootstrap.py showing pause-for-update and drain logic
resource: agentmemory://observation/obs_mxyf95nk_61460ed3e57b
tags: ["gateway drain restart", "pause-for-update handler", "graceful shutdown", "venv handle release", "fileread"]
timestamp: 2026-12-22T08:08:18.656500+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

The agent read a section of run_bootstrap.py containing the gateway's drain and restart logic. The code manages state transitions to 'draining', handles pause-for-update requests from the updater, and decides between force restart and graceful service restart based on parameters. This reveals how the gateway safely releases venv file handles during code updates without tree-killing in-flight turns.

## Facts
- File read: /home/davec/.hermes/hermes-agent/gateway/run_bootstrap.py
- Offset: 360, Limit: 110, Status: ok, Duration: 37ms
- Code manages drain state transitions and RESTART_WAIT_REASON handling
- _pause_for_update_handler decides between force restart and graceful service restart
- Uses force_restart and request_service_restart from gateway.restart_when_idle
- Drain timeout defaults to 30.0 seconds when not forced
- store_pause tuple tracks (params["store_pause"], runner._restart_task)

## Concepts
- gateway drain restart
- pause-for-update handler
- graceful shutdown
- venv handle release

## Files
- `/home/davec/.hermes/hermes-agent/gateway/run_bootstrap.py`

_Importance: 5 · Confidence: 1_
