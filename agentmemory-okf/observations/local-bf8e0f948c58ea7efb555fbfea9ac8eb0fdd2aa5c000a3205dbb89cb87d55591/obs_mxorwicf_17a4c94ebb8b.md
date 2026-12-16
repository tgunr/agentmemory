---
type: Error
title: Terminal command blocked by safety policy
description: Attempted to run a complex command involving file deletion and background process execution
resource: agentmemory://observation/obs_mxorwicf_17a4c94ebb8b
tags: ["command safety policy", "background process execution", "shell script debugging", "error"]
timestamp: 2026-12-15T14:04:41.823681+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent attempted to execute a compound shell command to clean up temporary logs and start a background process for warp-oss. The terminal tool blocked the execution due to security policies against running destructive commands (rm) in single-query mode without explicit user approval.

## Facts
- Command included 'rm -f /tmp/warp-launch.out /tmp/warp-launch.err'
- System flagged the command as dangerous because it attempted to delete files in a sensitive path during a non-interactive single-query run
- The blocked command intended to launch 'warp-oss' in the background and tail its logs

## Concepts
- command safety policy
- background process execution
- shell script debugging

## Files
- `~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `/tmp/warp-launch.out`
- `/tmp/warp-launch.err`

_Importance: 5 · Confidence: 1_
