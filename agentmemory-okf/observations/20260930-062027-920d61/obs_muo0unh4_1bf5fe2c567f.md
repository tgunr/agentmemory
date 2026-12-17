---
type: CommandRun
title: Verify Hermes backend port and API latency
description: Testing /api/profiles and /api/sessions endpoints
resource: agentmemory://observation/obs_muo0unh4_1bf5fe2c567f
tags: ["API latency testing", "Backend service discovery", "HTTP 000 error", "commandrun"]
timestamp: 2026-09-30T11:28:18.517813+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The command attempted to identify the backend port and measure API latency for profiles and sessions. Both API calls returned an unexpected HTTP 000 status, and the session parsing script failed because the temporary JSON file was not correctly written or found.

## Facts
- Hermes backend is listening on 127.0.0.1:62394
- /api/profiles returned HTTP 000 (likely invalid or empty response)
- /api/sessions returned HTTP 000
- Python script failed with FileNotFoundError for /tmp/hermes-verify-sess.json

## Concepts
- API latency testing
- Backend service discovery
- HTTP 000 error

## Files
- `/tmp/d2.log`
- `/tmp/hermes-verify-sess.json`

_Importance: 4 · Confidence: 1_
