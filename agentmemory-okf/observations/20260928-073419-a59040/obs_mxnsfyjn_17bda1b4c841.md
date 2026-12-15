---
type: CommandRun
title: Inspect Hermes Gateway processes
description: Running ps to identify PID and working directory for gateway processes
resource: agentmemory://observation/obs_mxnsfyjn_17bda1b4c841
tags: ["process inspection", "hermes_cli", "python subprocess", "osascript", "commandrun"]
timestamp: 2026-12-14T21:32:03.107134+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a command to inspect specific PIDs (34480, 34487) related to the Hermes gateway. This confirms the process hierarchy, the command being executed, and the working directory.

## Facts
- PID 34480 is running an osascript wrapper for the hermes_cli
- PID 34487 is running python3 -m hermes_cli.main --profile default gateway
- The current working directory (PWD) for the gateway process is /Users/davec/.hermes/hermes-agent
- Logs are being redirected to /Users/davec/.hermes/logs/gateway-stdio.log

## Concepts
- process inspection
- hermes_cli
- python subprocess
- osascript

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/logs/gateway-stdio.log`

_Importance: 3 · Confidence: 1_
