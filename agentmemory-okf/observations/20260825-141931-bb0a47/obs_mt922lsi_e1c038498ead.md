---
type: CommandRun
title: Port 8080 occupied by python3.1 process
description: Checked TCP listeners on ports 8080, 8083, and 8000
resource: agentmemory://observation/obs_mt922lsi_e1c038498ead
tags: ["TCP port listening", "lsof", "process port occupancy", "commandrun"]
timestamp: 2026-08-25T19:26:14.221397+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

A terminal command checked for TCP listeners on ports 8080, 8083, and 8000. Only port 8080 matched, occupied by a python3.1 process running as user davec with PID 23144 on localhost. Ports 8083 and 8000 had no matching listeners.

## Facts
- Command: lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(8080|8083|8000)\b' || echo '__NO_MATCH__'
- Process python3.1 (PID 23144, user davec) listens on TCP 127.0.0.1:8080 (LISTEN)
- No listeners found on ports 8083 or 8000
- Exit code 0, no error

## Concepts
- TCP port listening
- lsof
- process port occupancy

_Importance: 3 · Confidence: 1_
