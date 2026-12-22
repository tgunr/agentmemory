---
type: CommandRun
title: Blocked hermes gateway restart from inside gateway process
description: Terminal command rejected with SIGTERM propagation warning
resource: agentmemory://observation/obs_mxyezojn_271e69fea18e
tags: ["gateway process self-restart protection", "SIGTERM propagation to child processes", "hermes CLI gateway management", "commandrun"]
timestamp: 2026-12-22T08:00:56.579105+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command attempting to restart the Hermes gateway was blocked because the gateway process cannot terminate itself; SIGTERM would propagate to child processes and kill the command before completion. The system instructs the operator to run the restart from a separate shell outside the running gateway.

## Facts
- Tool: terminal, command: hermes gateway restart 2>&1 | tail -20, timeout: 180s
- Status: error, is_error: true, exit_code: 1, duration_ms: 19
- Blocked reason: restarting/stopping/uninstalling the gateway from inside the gateway process would kill itself because SIGTERM propagates to child processes
- Required action: run `hermes gateway restart` from a separate shell outside the running gateway
- Task ID: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
- Tool call ID: call_00c7aa56dff3c841d1dc09be

## Concepts
- gateway process self-restart protection
- SIGTERM propagation to child processes
- hermes CLI gateway management

_Importance: 5 · Confidence: 1_
