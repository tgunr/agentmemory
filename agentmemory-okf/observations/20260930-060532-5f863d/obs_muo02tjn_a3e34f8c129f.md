---
type: CommandRun
title: Hermes gateway PID file contains JSON, breaking ps lookup
description: Diagnostic shell command to inspect gateway process
resource: agentmemory://observation/obs_muo02tjn_a3e34f8c129f
tags: ["hermes gateway", "process monitoring", "PID file format", "commandrun"]
timestamp: 2026-09-30T11:06:40.017665+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command read the Hermes gateway PID file and attempted to inspect the running process with ps. The PID file stores structured JSON rather than a bare PID, so the command substitution fed invalid input to ps, causing it to fail. Despite the failure, the output revealed the gateway is running as PID 75717 via hermes_cli/main.py with the --external-supervisor flag.

## Facts
- PID file at /Users/davec/.hermes/gateway.pid contains JSON, not a raw numeric PID
- Gateway PID is 75717, kind: hermes-gateway
- Process command: /Users/davec/.hermes/hermes-agent/hermes_cli/main.py gateway run --external-supervisor
- start_time: 179076487961, hermes_home: /Users/davec/.hermes
- The shell command substitution passed the entire JSON blob to ps -p, producing "Invalid process id" errors for each JSON token

## Concepts
- hermes gateway
- process monitoring
- PID file format

## Files
- `/Users/davec/.hermes/gateway.pid`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 4 · Confidence: 1_
