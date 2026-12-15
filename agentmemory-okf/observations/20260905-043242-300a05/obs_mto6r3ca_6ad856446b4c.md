---
type: Search
title: Search logs for session 404 errors
description: Investigating session not found errors in webui logs
resource: agentmemory://observation/obs_mto6r3ca_6ad856446b4c
tags: ["404 Not Found", "session management", "API error logging", "search"]
timestamp: 2026-09-05T09:33:47.812239+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

The search through Hermes logs revealed a pattern of 404 Not Found errors specifically targeting a single session ID. This suggests a session expiration or a mismatch between the client and the session store, while the service itself remains healthy.

## Facts
- Repeated 404 errors for GET /api/session/status?session_id=20260805_055554_5fae0e
- Errors occur consistently in /Users/davec/.hermes/logs/webui.log
- Requests are coming from remote IP 10.1.2.1 with varying forwarded_for addresses
- Health checks (/health) are returning 200 OK, indicating the service is up

## Concepts
- 404 Not Found
- session management
- API error logging

## Files
- `/Users/davec/.hermes/logs/webui.log`

_Importance: 5 · Confidence: 1_
