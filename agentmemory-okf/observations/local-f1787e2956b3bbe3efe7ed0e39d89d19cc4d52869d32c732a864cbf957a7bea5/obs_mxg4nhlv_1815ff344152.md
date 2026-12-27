---
type: CommandRun
title: SSH to pro.local lists Time Machine related processes
description: Ran lsof grep for timemachine via sudo on remote macOS host
resource: agentmemory://observation/obs_mxg4nhlv_1815ff344152
tags: ["SSH remote command execution", "lsof process listing", "Time Machine backupd", "macOS 시스템 프로세스", "commandrun"]
timestamp: 2026-12-09T12:51:40.387691+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An SSH command was run against pro.local to list processes matching "timemachine" via lsof. The command completed successfully in ~7.6 seconds and returned 11 process entries, including Time Machine and backupd-related processes, indicating active backup activity on the remote macOS host.

## Facts
- Tool: terminal, command executed via SSH to pro.local with BatchMode and 15s ConnectTimeout
- Command: sudo -n lsof 2>/dev/null | grep -i "timemachine" | awk "{print $1, $2}" | sort -u | head -20
- Duration: 7582 ms, exit code: 0, no error
- Processes returned: SystemUIS 623, TimeMachi 1396, TimeMachi 23484, UserEvent 360, backupd 79931, backupd-h 79347, chronod 720, diskimage 79609, lsd 481, mds 387, mdworker_ 80056
- Key Time Machine/backup processes identified: TimeMachi (PIDs 1396, 23484), backupd (79931), backupd-h (79347)

## Concepts
- SSH remote command execution
- lsof process listing
- Time Machine backupd
- macOS 시스템 프로세스

_Importance: 5 · Confidence: 1_
