---
type: FileRead
title: Read first 30 lines of imgtagplus API docs
description: /Users/davec/Desktop/DXF/imgtagplus/docs/API.md (395 lines total, truncated)
resource: agentmemory://observation/obs_muokkl4k_d42ed9b2c327
tags: ["FastAPI local API server", "CORS origin validation", "rate limiting sliding window", "HTTP security headers middleware", "fileread"]
timestamp: 2026-09-30T20:40:21.233468+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Read the first 30 lines of the imgtagplus API documentation, which covers base assumptions, security headers, origin validation for mutating requests, and the start of a rate limiting table. The document is truncated and continues beyond line 30.

## Facts
- API.md documents local HTTP surface of imgtagplus/server.py, a FastAPI app for bundled local web UI, not multi-user remote service
- Default bind address is 127.0.0.1:5000; one active tagging job at a time; JSON responses unless noted
- OpenAPI docs exposed at /docs when server runs
- Security middleware adds X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer, restrictive CSP
- POST/PUT/DELETE subject to origin validation: only localhost/127.0.0.1 accepted, foreign Origin gets HTTP 403
- Rate limiting per client IP using sliding 10-second window (details continued after line 30)
- File is 395 lines, 9812 bytes, read truncated at 30 lines; offset=31 to continue

## Concepts
- FastAPI local API server
- CORS origin validation
- rate limiting sliding window
- HTTP security headers middleware

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`

_Importance: 4 · Confidence: 1_
