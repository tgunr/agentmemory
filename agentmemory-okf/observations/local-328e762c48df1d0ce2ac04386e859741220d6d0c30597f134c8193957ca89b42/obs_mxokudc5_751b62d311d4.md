---
type: CommandRun
title: Inspect external-supervisor processes
description: Running ps and pgrep to identify active supervisor processes
resource: agentmemory://observation/obs_mxokudc5_751b62d311d4
tags: ["process hierarchy", "external-supervisor", "hermes-agent", "process management", "commandrun"]
timestamp: 2026-12-15T10:47:04.709417+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 4
confidence: 1
---
# Summary

The user executed commands to find processes related to 'external-supervisor'. The output reveals a hierarchy where an osascript process manages the hermes gateway, which in turn uses a Python script for agent management and update recovery logic.

## Facts
- PID 3748 is an osascript process running a JavaScript bridge to execute hermes gateway.
- PID 3749 is a Python 3.14.9 process managing hermes-agent lifecycle/updates.
- The system is using a custom hermes-agent/gateway architecture with an external-supervisor.
- Logs are directed to /Users/davec/.hermes/logs/gateway.log and gateway.error.log.

## Concepts
- process hierarchy
- external-supervisor
- hermes-agent
- process management

## Files
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
