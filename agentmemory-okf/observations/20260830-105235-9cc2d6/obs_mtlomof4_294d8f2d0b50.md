---
type: CommandRun
title: Gateway port 8787 health probe
description: Local curl check of root, /health, and /status on 127.0.0.1:8787
resource: agentmemory://observation/obs_mtlomof4_294d8f2d0b50
tags: ["gateway health check", "local port probe", "HTTP status endpoint", "commandrun"]
timestamp: 2026-09-03T15:30:56.413736+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

The local gateway on port 8787 was reachable and reported a healthy status with zero active sessions. This indicates the service is responding, though the truncated output did not show the full body of all three endpoints.

## Facts
- Command probed http://127.0.0.1:8787/ and the /health and /status endpoints using curl -s.
- The probe returned exit code 0.
- Observed JSON response included "status": "ok" and "sessions": 0.

## Concepts
- gateway health check
- local port probe
- HTTP status endpoint

_Importance: 3 · Confidence: 1_
