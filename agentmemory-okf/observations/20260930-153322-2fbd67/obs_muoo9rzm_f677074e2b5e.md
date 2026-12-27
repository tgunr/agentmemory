---
type: CommandRun
title: Port 5000 health check fails; expected service not running
description: Diagnostic command checking process PID 88405 and local HTTP endpoints
resource: agentmemory://observation/obs_muoo9rzm_f677074e2b5e
tags: ["process health check", "port conflict", "HTTP 403 Forbidden", "commandrun"]
timestamp: 2026-09-30T22:23:55.376110+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A diagnostic command verified that process 88405 is no longer alive and probed port 5000 on localhost. Both /health and / return 403 Forbidden served by AirTunes/980.77.5, indicating the expected application is not running on that port and an Apple system service is occupying it instead.

## Facts
- Process PID 88405 is dead: [Errno 3] No such process
- GET http://127.0.0.1:5000/health returns HTTP 403 Forbidden with empty body
- GET http://127.0.0.1:5000/ returns HTTP 403 Forbidden with empty body
- Port 5000 is occupied by AirTunes/980.77.5 (Apple service), not the target application
- Response headers include X-Apple-ProcessingTime and X-Apple-RequestReceivedTimestamp

## Concepts
- process health check
- port conflict
- HTTP 403 Forbidden

_Importance: 4 · Confidence: 1_
