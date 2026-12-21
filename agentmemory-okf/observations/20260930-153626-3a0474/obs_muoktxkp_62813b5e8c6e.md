---
type: FileRead
title: Read CSRF origin middleware tests
description: test_server_origin.py for imgtagplus/server.py
resource: agentmemory://observation/obs_muoktxkp_62813b5e8c6e
tags: ["CSRF origin middleware", "FastAPI TestClient", "cross-origin request filtering", "imgtagplus", "fileread"]
timestamp: 2026-09-30T20:47:37.252992+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Read a test file covering CSRF origin validation for the imgtagplus FastAPI app. The tests verify that foreign origins are rejected with a 403 "cross-origin request" response, while loopback, same-host, and missing Origin headers pass through to downstream sandbox checks. This documents the expected cross-origin request filtering behavior.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py
- Tests CSRF origin middleware in imgtagplus/server.py using FastAPI TestClient
- Four test functions: test_origin_loopback_accepted, test_origin_same_host_header_accepted, test_origin_foreign_rejected, test_no_origin_header_passes_through
- Foreign origin http://evil.example.com returns 403 with detail "Forbidden: cross-origin request"
- Loopback (http://localhost:5000) and same-host origins pass middleware and reach sandbox checks (status 400/403, not CSRF message)
- Requests without Origin header pass through the middleware unblocked

## Concepts
- CSRF origin middleware
- FastAPI TestClient
- cross-origin request filtering
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py`

_Importance: 4 · Confidence: 1_
