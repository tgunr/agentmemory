---
type: Search
title: Searched restart references in Hermes agent codebase
description: Grep for restart/SIGUSR1 patterns across CLI, gateway, and server files
resource: agentmemory://observation/obs_mxyf2rao_02db6b2582bd
tags: ["restart when idle", "graceful shutdown", "SIGUSR1", "background delegations", "Hermes agent", "search"]
timestamp: 2026-12-22T08:03:20.112218+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command searched three Python files for restart-related patterns and printed restart_when_idle.py. The output revealed the Hermes agent's graceful restart mechanism: it waits for the gateway to go idle rather than refusing work immediately, counts background delegations and watched processes as active work, and only force-stops via an explicit force flag while SIGTERM retains immediate-stop semantics.

## Facts
- Command searched commands.py, tui_gateway/server.py, and cli.py for "restart", name="restart", restart_when_idle, and SIGUSR1
- commands.py:307 defines CommandDef("restart", "Gracefully restart the gateway after draining active runs", "Session")
- restart_when_idle.py implements graceful restart that waits for idleness without refusing new work during the wait
- SIGUSR1, /restart endpoint, hermes gateway restart command, and updater's pause-for-update all trigger restarts
- Background delegations, notify-watched processes, and queued completion notices count as active work during restart wait
- Only explicit force (pause-for-update with {"force": true}) stops live work; SIGTERM keeps immediate-stop meaning
- Output exit code was 0, duration 162ms, no error

## Concepts
- restart when idle
- graceful shutdown
- SIGUSR1
- background delegations
- Hermes agent

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/home/davec/.hermes/hermes-agent/cli.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`

_Importance: 5 · Confidence: 1_
