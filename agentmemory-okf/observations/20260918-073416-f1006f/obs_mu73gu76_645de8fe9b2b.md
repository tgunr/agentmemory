---
type: CommandRun
title: Local health probe on port 3111 returned 404
description: Terminal check of http://127.0.0.1:3111 endpoints and listening process
resource: agentmemory://observation/obs_mu73gu76_645de8fe9b2b
tags: ["HTTP health check", "liveness probe", "curl", "lsof port inspection", "agentmemory", "commandrun"]
timestamp: 2026-09-18T15:09:27.903225+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A local health check against the service on 127.0.0.1:3111 returned 404 for /health and empty output for /agentmemory/liveness. The port is associated with PID 37424 (process iii, user davec), although lsof displayed the endpoint as localhost:wsynch. This may indicate the service is listening but the expected route or port representation differs.

## Facts
- curl to http://127.0.0.1:3111/health with -i -m 10 returned HTTP/1.1 404 Not Found with content-length 0 and date Fri, 18 Sep 2026 15:09:27 GMT.
- curl to http://127.0.0.1:3111/agentmemory/liveness returned no visible output.
- lsof -i :3111 showed process iii with PID 37424, user davec, FD 9u, IPv4 TCP localhost:wsynch in LISTEN state.
- The combined command exited with code 0.

## Concepts
- HTTP health check
- liveness probe
- curl
- lsof port inspection
- agentmemory

_Importance: 2 · Confidence: 1_
