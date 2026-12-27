---
type: CommandRun
title: Node.js server verified listening on port 8443
description: Port occupancy and HTTP health check on localhost
resource: agentmemory://observation/obs_mtr3z6ez_19311dbeb0c2
tags: ["port listening check", "lsof", "curl HTTP health check", "Node.js server", "commandrun"]
timestamp: 2026-09-07T10:39:24.724267+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 3
confidence: 1
---
# Summary

A terminal command checked whether port 8443 was in use and whether an HTTP endpoint responded. The output shows a Node.js process (PID 43024) listening on all interfaces IPv6 port 8443, and curl received HTTP 200, confirming the server is running and healthy.

## Facts
- Command: lsof -nP -iTCP:8443 -sTCP:LISTEN 2>/dev/null | tail -1; curl -s -o /dev/null -w "HTTP %{http_code}\n" http://localhost:8443/
- Process: node PID 43024 user davec, fd 15u, IPv6, listening on TCP *:8443
- HTTP response: HTTP 200 from http://localhost:8443/
- Exit code: 0, no errors

## Concepts
- port listening check
- lsof
- curl HTTP health check
- Node.js server

_Importance: 3 · Confidence: 1_
