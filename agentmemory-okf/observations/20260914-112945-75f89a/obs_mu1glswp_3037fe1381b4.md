---
type: CommandRun
title: List recent Hermes logs
description: Checking for available log files in ~/.hermes/logs/
resource: agentmemory://observation/obs_mu1glswp_3037fe1381b4
tags: ["log rotation", "system logging", "Hermes logs", "commandrun"]
timestamp: 2026-09-14T16:30:37.437091+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the 10 most recent log files in the Hermes logs directory. This was done to identify which log files are available for troubleshooting or debugging purposes.

## Facts
- The most recent log file is /Users/davec/.hermes/logs/desktop.log
- Other active logs include webui-watchdog.log
- Bootstrap logs are timestamped, with the latest being from 2026-07-08

## Concepts
- log rotation
- system logging
- Hermes logs

## Files
- `/Users/davec/.hermes/logs/desktop.log`
- `/Users/davec/.hermes/logs/webui-watchdog.log`
- `/Users/davec/.hermes/logs/bootstrap-2026-07-08T07-15-11-337Z.log`

_Importance: 2 · Confidence: 1_
