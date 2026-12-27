---
type: CommandRun
title: Listed Hermes processes and loopback listening ports
description: Diagnostic shell command ran date, ps aux filtered for Hermes, and lsof for 127.0.0.1 listeners
resource: agentmemory://observation/obs_muo0m83e_c0f3e2b878d1
tags: ["Hermes agent", "process inspection", "lsof", "loopback TCP listeners", "local services", "commandrun"]
timestamp: 2026-09-30T11:21:45.335568+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

A diagnostic shell command enumerated running Hermes processes and loopback TCP listeners. It confirmed several Hermes Python 3.14 worker processes and osascript invocations of the hermes CLI, while showing local services such as Redis, Ollama, and various node/Python ports. This can help identify Hermes runtime activity and potential port conflicts.

## Facts
- System time reported as Wed Sep 30 06:21:45 CDT 2026.
- Multiple Hermes-related Python 3.14 processes were running via /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3, with PIDs 93208, 75717, 75669, 99370, and 99153.
- An osascript process (PID 75660) invoked /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes --run-module hermes_...
- Loopback listeners included Redis on 127.0.0.1:6379, Python on 5001 and 5000, plus ports 22222, 2432, 3111, 3112, 3113, 34344, 8002, 64832, 57263 (Ollama), 9277, and SSH ports 60932 and 60917.

## Concepts
- Hermes agent
- process inspection
- lsof
- loopback TCP listeners
- local services

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 2 · Confidence: 1_
