---
type: CommandRun
title: Health check probe on port 5002
description: curl to 127.0.0.1 and localhost /health endpoints
resource: agentmemory://observation/obs_mwza9ztu_ea24b9330f89
tags: ["health endpoint", "uvicorn", "IPv4-only binding", "DNS resolution localhost", "commandrun"]
timestamp: 2026-11-27T17:57:03.522580+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

A diagnostic curl confirmed the app's health endpoint is reachable on 127.0.0.1:5002 and returns 200 OK from uvicorn. localhost resolution attempted IPv6 ::1 first (refused) before falling back to IPv4, indicating the server binds only to IPv4.

## Facts
- Service on 127.0.0.1:5002/health returns HTTP 200 OK with JSON body (15 bytes)
- Server is uvicorn; response includes security headers (x-frame-options DENY, x-content-type-options nosniff, CSP, referrer-policy)
- localhost resolves to IPv6 ::1 first, connection refused on ::1:5002, then falls back to 127.0.0.1 which succeeds
- Service binds IPv4 only; no IPv6 listener on port 5002

## Concepts
- health endpoint
- uvicorn
- IPv4-only binding
- DNS resolution localhost

_Importance: 3 · Confidence: 1_
