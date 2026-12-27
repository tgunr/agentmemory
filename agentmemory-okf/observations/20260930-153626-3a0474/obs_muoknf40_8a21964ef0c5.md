---
type: file_edit
title: Expanded origin allowlist in FastAPI security middleware
description: Modified add_security_headers middleware in server.py
resource: agentmemory://observation/obs_muoknf40_8a21964ef0c5
tags: ["FastAPI HTTP middleware", "CORS origin validation", "LAN client access", "file_edit"]
timestamp: 2026-09-30T20:42:33.406283+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

A patch updated the HTTP security middleware in server.py to broaden cross-origin request handling for mutating methods. The previous allowlist only permitted localhost and 127.0.0.1; the new version adds IPv6 loopback ::1 and dynamically includes the server's own Host header hostname, enabling LAN clients to use the UI while still rejecting other cross-origin POST/PUT/DELETE requests with a 403.

## Facts
- Patch applied to /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- Middleware now allows ::1 in addition to localhost and 127.0.0.1 for POST/PUT/DELETE origin checks
- Origin host matching the request Host header is dynamically added to allowed_hosts so LAN clients can access the UI
- Lint status: ok; patch succeeded
- Warning: server.py was previously read with pagination; remaining pages should be read before overwriting

## Concepts
- FastAPI HTTP middleware
- CORS origin validation
- LAN client access

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
