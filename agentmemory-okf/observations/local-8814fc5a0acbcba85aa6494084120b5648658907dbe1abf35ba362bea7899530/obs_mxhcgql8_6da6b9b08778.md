---
type: CommandRun
title: Check agentmemory process and port status
description: Verifying launchd agents, running processes, and network listening status
resource: agentmemory://observation/obs_mxhcgql8_6da6b9b08778
tags: ["launchd", "process monitoring", "network port status", "agentmemory", "commandrun"]
timestamp: 2026-12-10T09:18:08.540341+00:00
source: agentmemory
session_id: local-8814fc5a0acbcba85aa6494084120b5648658907dbe1abf35ba362bea7899530
importance: 4
confidence: 1
---
# Summary

The user executed a diagnostic command to verify the state of the agentmemory service. The output confirms that the launchd agent is active and a process is listening on TCP port 3111.

## Facts
- launchctl list shows agent 'com.github.agentmemory' (PID 1971)
- Process 'dist/index.mjs' is running with PID 7014
- Port 3111 is being listened to by PID 1971 (iii)

## Concepts
- launchd
- process monitoring
- network port status
- agentmemory

## Files
- `dist/index.mjs`

_Importance: 4 · Confidence: 1_
