---
type: CommandRun
title: Log directory health check and disk usage after cleanup
description: Inspected ~/.hermes/logs: sizes, disk pressure, live writers, and archive
resource: agentmemory://observation/obs_muo1ejxt_78d8a867d46b
tags: ["log rotation", "disk space monitoring", "log archiving", "shell diagnostics", "commandrun"]
timestamp: 2026-09-30T11:43:47.054052+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

A shell diagnostic ran inside ~/.hermes to inspect logs after cleanup. The logs directory totals 42MB, but the backing data volume is critically full at 98%. webui.error.log is the largest remaining log at ~11.7MB, while mcp-stderr.log and gateway.error.log showed no growth over 20 seconds, indicating their writers may be inactive. Four archived compressed logs from 06:43 exist in logs/archive/.

## Facts
- logs directory total size: 42M
- Data volume: 1.7Ti used, 41Gi available, 98% full
- Largest log: logs/webui.error.log at 11,916 KB
- agentmemory_observer_debug.log not found or inaccessible (ls error output)
- mcp-stderr.log and gateway.error.log stayed at 0 bytes over 20 seconds (no growth)
- Archive contains 4 gzipped logs from Sep 30 06:43: gateway.error, mcp-stderr, tui_gateway_crash, webui

## Concepts
- log rotation
- disk space monitoring
- log archiving
- shell diagnostics

## Files
- `~/.hermes/logs/`
- `~/.hermes/logs/archive/`

_Importance: 5 · Confidence: 1_
