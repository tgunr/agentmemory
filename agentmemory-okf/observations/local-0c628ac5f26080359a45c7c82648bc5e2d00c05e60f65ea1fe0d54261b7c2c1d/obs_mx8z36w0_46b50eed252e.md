---
type: CommandRun
title: Inspect running supervisor and gateway processes
description: Checking process list for external-supervisor and gateway run
resource: agentmemory://observation/obs_mx8z36w0_46b50eed252e
tags: ["process monitoring", "hermes gateway", "external-supervisor", "hermes_cli recovery", "commandrun"]
timestamp: 2026-12-04T12:41:32.064157+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

The user ran a command to identify active supervisor and gateway processes. The output reveals a complex process tree involving osascript, hermes gateway, and a Python-based recovery/repair mechanism within the hermes_cli module.

## Facts
- Detected multiple 'external-supervisor' PIDs: 16806, 21521, 21624, 25990
- PID 21521 is an osascript executing a hermes gateway command via shell
- PID 21624 is a Python process running a complex hermes_cli closure repair/recovery script
- Gateway logs are located at /Users/davec/.hermes/logs/gateway.log and gateway.error.log

## Concepts
- process monitoring
- hermes gateway
- external-supervisor
- hermes_cli recovery

## Files
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
