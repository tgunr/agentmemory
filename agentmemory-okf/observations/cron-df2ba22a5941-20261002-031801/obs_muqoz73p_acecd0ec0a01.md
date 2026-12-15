---
type: CommandRun
title: Inspect process listening on port 3111
description: Checking for active agentmemory service
resource: agentmemory://observation/obs_muqoz73p_acecd0ec0a01
tags: ["TCP LISTEN", "launchctl", "agentmemory", "process monitoring", "commandrun"]
timestamp: 2026-10-02T08:19:13.696275+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20261002_031801
importance: 3
confidence: 1
---
# Summary

The command identifies that the 'iii' process is running on localhost:3111. This process is managed by the 'com.github.agentmemory' launch agent, confirming the service is active and bound to that specific port.

## Facts
- Process 'iii' with PID 6730 is listening on TCP port 3111 (127.0.0.1)
- The PID 6730 is associated with launchctl agent 'com.github.agentmemory'
- The command also checked for smbfs filesystem warnings which were non-fatal

## Concepts
- TCP LISTEN
- launchctl
- agentmemory
- process monitoring

_Importance: 3 · Confidence: 1_
