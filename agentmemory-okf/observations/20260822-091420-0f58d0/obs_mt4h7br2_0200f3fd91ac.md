---
type: CommandRun
title: Listening network ports inspected via lsof
description: Filtered output for python/LISTEN excluding node, npx, watchdog
resource: agentmemory://observation/obs_mt4h7br2_0200f3fd91ac
tags: ["lsof network port discovery", "listening services", "macOS", "commandrun"]
timestamp: 2026-08-22T14:30:57.852291+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

Ran lsof to enumerate listening TCP sockets on macOS, filtering for Python processes and LISTEN state while excluding node, npx, and watchdog. Several Python services are active on localhost ports 5001, 22222, 8083, plus one on all interfaces at port 8787. Redis and Java services are also running, along with various macOS system daemons.

## Facts
- Command: lsof -i -P -n | grep -E "python|LISTEN" | grep -v "node\|npx\|watchdog" | head -20
- User: davec; exit code 0; no error
- Python processes listening on TCP 127.0.0.1:5001, *:8787, 127.0.0.1:22222, 127.0.0.1:8083
- Redis server listening on 127.0.0.1:6379 and [::1]:6379
- Java process listening on TCP *:4444
- System services rapportd (ports 49152, 55263, 55264), ControlCenter (7000, 5000), mediashar (3689), and iii (3111, 3112, 49134) also listening

## Concepts
- lsof network port discovery
- listening services
- macOS

_Importance: 5 · Confidence: 1_
