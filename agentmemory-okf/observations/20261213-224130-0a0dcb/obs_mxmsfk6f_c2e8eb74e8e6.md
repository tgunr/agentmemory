---
type: CommandRun
title: AgentMemory log rotation and growth inspection
description: Terminal command checking /tmp agentmemory logs, growth rate, rotate.log tail, and LaunchAgent plist
resource: agentmemory://observation/obs_mxmsfk6f_c2e8eb74e8e6
tags: ["log rotation", "LaunchAgent plist", "shell script", "ログローテーション", "commandrun"]
timestamp: 2026-12-14T04:43:58.311928+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command inspected the agentmemory logging setup on a macOS system. It confirmed stdout.log is ~23 MB and growing steadily, reviewed the rotation history showing multiple GB-scale rotations including one ~351 GB event, and displayed the LaunchAgent plist that runs the rotation script every 15 minutes. Several rotation attempts were terminated mid-copy/compress, indicating possible instability in the rotation process.

## Facts
- Command completed successfully (exit_code 0, is_error false) after 20296 ms
- /tmp/agentmemory.stderr.log is 106 KB; /tmp/agentmemory.stdout.log is 23 MB
- stdout.log grew 34 KB over 20 seconds (~1.7 KB/s)
- Rotation script: /Users/davec/.agentmemory/rotate-agentmemory-logs.sh
- Rotated logs stored as .gz in /Users/davec/.agentmemory/logs/
- Largest rotation was 351531551937 bytes (~351 GB) at 2026-12-13T19:26:04Z
- Some rotation runs were terminated with signal 15 during cp/gzip steps
- LaunchAgent plist: ~/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist, label com.davec.agentmemory-logrotate
- Plist StartInterval is 900 seconds (15 min), RunAtLoad true, logs to rotate.log

## Concepts
- log rotation
- LaunchAgent plist
- shell script
- ログローテーション

## Files
- `/tmp/agentmemory.stderr.log`
- `/tmp/agentmemory.stdout.log`
- `/Users/davec/.agentmemory/logs/rotate.log`
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`

_Importance: 5 · Confidence: 1_
