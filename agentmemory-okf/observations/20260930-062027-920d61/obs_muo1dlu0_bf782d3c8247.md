---
type: CommandRun
title: Archived large Hermes logs and reclaimed disk space
description: Truncated large log files after archiving their last 2000 lines and removing rotated logs
resource: agentmemory://observation/obs_muo1dlu0_bf782d3c8247
tags: ["log rotation", "disk space reclamation", "gzip compression", "log truncation", "lsof file descriptor inspection", "commandrun"]
timestamp: 2026-09-30T11:43:02.854198+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

A terminal cleanup command compressed the final 2000 lines of the four largest Hermes logs, then truncated those logs in place and deleted rotated .1 and .2 archives. This recovered disk space on a volume that was 98% full and left compressed snapshots in logs/archive. The command completed successfully.

## Facts
- Before cleanup, the ~/.hermes/logs directory was 783M, and the /System/Volumes/Data volume showed 1.7Ti used with 41Gi available (98%).
- lsof showed multiple python3.1 processes (PIDs 6719, 7054, 7291, 75669, 75717, 75901, 93208, 93250, 99439, 99521) and osascript PID 75660 holding log file descriptors.
- Archived the last 2000 lines of logs/mcp-stderr.log from 420368 KB to logs/archive/mcp-stderr-20260930-064302.log.gz at 8 KB.
- Archived logs/tui_gateway_crash.log from 141344 KB to logs/archive/tui_gateway_crash-20260930-064302.log.gz at 12 KB.
- Archived logs/webui.log from 98820 KB to logs/archive/webui-20260930-064302.log.gz at 20 KB.
- Archived logs/gateway.error.log from 59172 KB to logs/archive/gateway.error-20260930-064302.log.gz at 12 KB.
- Truncated logs/mcp-stderr.log, logs/tui_gateway_crash.log, logs/webui.log, and logs/gateway.error.log in place to zero bytes.
- Removed rotated logs logs/agent.log.1 (5124 KB), logs/desktop.log.1 (10244 KB), logs/errors.log.1 (2040 KB), and logs/gateway.log.1 (5124 KB).
- Removed rotated logs logs/agent.log.2 (5112 KB), logs/desktop.log.2 (10244 KB), and logs/errors.log.2 (2040 KB).
- Command exited with code 0.

## Concepts
- log rotation
- disk space reclamation
- gzip compression
- log truncation
- lsof file descriptor inspection

## Files
- `logs/mcp-stderr.log`
- `logs/tui_gateway_crash.log`
- `logs/webui.log`
- `logs/gateway.error.log`
- `logs/archive/mcp-stderr-20260930-064302.log.gz`
- `logs/archive/tui_gateway_crash-20260930-064302.log.gz`
- `logs/archive/webui-20260930-064302.log.gz`
- `logs/archive/gateway.error-20260930-064302.log.gz`
- `logs/agent.log.1`
- `logs/desktop.log.1`
- `logs/errors.log.1`
- `logs/gateway.log.1`
- `logs/agent.log.2`
- `logs/desktop.log.2`
- `logs/errors.log.2`

_Importance: 5 · Confidence: 1_
