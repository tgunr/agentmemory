---
type: CommandRun
title: lsof connection check for PID 75292 returned empty
description: Inspected TCP and unix domain sockets of process 75292
resource: agentmemory://observation/obs_mvwoun7q_8b2fb7b164d4
tags: ["lsof", "process inspection", "network connections", "unix domain sockets", "commandrun"]
timestamp: 2026-10-31T17:42:00.705868+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 2
confidence: 1
---
# Summary

An lsof command was executed against process 75292 to list TCP and unix domain socket connections, excluding established HTTPS connections. The command returned no output with exit code 0, indicating either the process has no matching connections or does not exist. This is a routine process/network inspection with no changes made.

## Facts
- Command: lsof -p 75292 2>/dev/null | awk '/TCP|unix/ && !/ESTABLISHED.*https/' | head -20
- Output was empty
- Exit code 0, no error
- No matching TCP or unix connections found for PID 75292

## Concepts
- lsof
- process inspection
- network connections
- unix domain sockets

_Importance: 2 · Confidence: 1_
