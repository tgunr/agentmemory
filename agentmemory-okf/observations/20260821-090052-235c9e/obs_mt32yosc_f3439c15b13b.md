---
type: CommandRun
title: Blocked gateway inspection command from inside gateway process
description: Terminal command attempting to inspect hermes_cli and gateway.run module paths was blocked
resource: agentmemory://observation/obs_mt32yosc_f3439c15b13b
tags: ["gateway process isolation", "SIGTERM propagation", "hermes CLI", "hermes gateway restart", "commandrun"]
timestamp: 2026-08-21T15:04:34.040648+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

An attempt to inspect Python module locations and modification timestamps for hermes_cli and gateway.run was blocked by the system because running such commands from inside the gateway process risks SIGTERM propagation that would kill the gateway. The engine advises performing gateway restart operations from outside the gateway process in a separate shell.

## Facts
- Command: python3 -c importing hermes_cli and gateway.run, printing __file__ and mtime values
- Exit code: 1, status: error
- Error message: Command or referenced script cannot restart or stop the gateway from inside the gateway process
- Reason: SIGTERM propagates to child processes, so the gateway would kill the command before completion
- Referenced path: /Users/davec/.hermes/hermes-agent/cli.py
- Recommended action: Run `hermes gateway restart` from a separate shell outside the running gateway

## Concepts
- gateway process isolation
- SIGTERM propagation
- hermes CLI
- hermes gateway restart

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
