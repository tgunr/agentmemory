---
type: CommandRun
title: Located Hermes gateway log files
description: Terminal command found gateway logs under /Users/davec/.hermes and tailed gateway-starts.log
resource: agentmemory://observation/obs_mta957xu_fec73c267a0b
tags: ["gateway logs", "log file discovery", "Hermes", "commandrun"]
timestamp: 2026-08-26T15:31:59.725262+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 2
confidence: 1
---
# Summary

A terminal command searched for Hermes gateway logs across Library/Logs and ~/.hermes, discovering several log files including gateway.log, gateway.error.log, and diagnostic files. It then tailed /Users/davec/.hermes/gateway-starts.log filtering for error, turboquant, connect, and timeout keywords. This matters for debugging gateway connectivity or crash issues.

## Facts
- Multiple gateway log files exist under /Users/davec/.hermes/ including gateway.log, gateway.error.log, gateway-starts.log, gateway-restart.log, and crash/shutdown diagnostics
- Profile-specific logs exist under /Users/davec/.hermes/profiles/personal/logs/ and /Users/davec/.hermes/profiles/develop/
- The tail command used /Users/davec/.hermes/gateway-starts.log as the target log file
- Command exit code was 0 with no errors

## Concepts
- gateway logs
- log file discovery
- Hermes

## Files
- `/Users/davec/.hermes/gateway-starts.log`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/logs/gateway-restart.log`
- `/Users/davec/.hermes/logs/gateway-shutdown-diag.log`
- `/Users/davec/.hermes/logs/tui_gateway_crash.log`

_Importance: 2 · Confidence: 1_
