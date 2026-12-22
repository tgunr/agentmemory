---
type: CommandRun
title: Inspected _spawn_gateway_restart function in web_server.py
description: grep output showing gateway restart coalescing logic
resource: agentmemory://observation/obs_mxyf83dq_3842f261cb06
tags: ["gateway restart coalescing", "subprocess reuse and concurrency control", "safe-shutdown plan", "commandrun"]
timestamp: 2026-12-22T08:07:29.054771+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal grep command extracted the _spawn_gateway_restart function from hermes_cli/web_server.py. The function manages gateway restarts with coalescing logic to prevent concurrent restart races, reusing in-flight or recent child processes within a cooldown window. This is part of the safe-shutdown architecture where interrupt restarts supersede drains, and orphan reaping is deliberately separated from the spawn logic.

## Facts
- Function _spawn_gateway_restart is defined at line 736 of /home/davec/.hermes/hermes-agent/hermes_cli/web_server.py
- It spawns ``hermes gateway restart`` and returns ``(proc, reused)`` tuple
- Live child processes are reused to prevent concurrent children racing on kill-and-start path (#89034)
- Requests within GATEWAY_RESTART_COOLDOWN_SECONDS for the same profile coalesce onto the last spawn
- The ``interrupt`` parameter adds ``--interrupt`` flag for the user-commanded force path (POST /api/gateway/restart)
- Orphan reaping (#77276) runs in _cmd_restart's multiplexer guard, not here, to avoid killing gateway then having child refuse replacement (#125394)
- Related to safe-shutdown plan D6, commit 19b26244046
- Uses global _LAST_GATEWAY_RESTART to track recent spawns
- Raises RuntimeError if gateway restart already in progress for another profile

## Concepts
- gateway restart coalescing
- subprocess reuse and concurrency control
- safe-shutdown plan

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`

_Importance: 5 · Confidence: 1_
