---
type: CommandRun
title: Inspect Warp application logs
description: Checking for SQLite errors and log rotation status
resource: agentmemory://observation/obs_mxorvq4t_d95209cb726c
tags: ["SQLite error", "missing database table", "log rotation", "app state persistence", "commandrun"]
timestamp: 2026-12-15T14:04:05.261880+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 6
confidence: 1
---
# Summary

Executed terminal commands to list and tail Warp application logs. The logs reveal a persistent SQLite error indicating a missing 'welcome_panes' table, which may be preventing the application from correctly saving its state.

## Facts
- The log `openwarp.log` shows recurring SQLite errors: "no such table: welcome_panes".
- The error occurs during `DELETE FROM welcome_panes` and while saving app state.
- Database directory permissions are 40755 and file permissions are 100644.
- Multiple rotated log files exist for both `openwarp.log` and `warp-oss.log`.

## Concepts
- SQLite error
- missing database table
- log rotation
- app state persistence

## Files
- `~/Library/Logs/openwarp.log`
- `~/Library/Logs/warp-oss.log`

_Importance: 6 · Confidence: 1_
