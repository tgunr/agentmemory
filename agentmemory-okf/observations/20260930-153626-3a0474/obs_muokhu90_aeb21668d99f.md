---
type: FileRead
title: Read server.py lines 140-199 (SSE logging, security middleware, static routes)
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muokhu90_aeb21668d99f
tags: ["Server-Sent Events (SSE)", "logging handler", "security middleware / CSP", "FastAPI middleware", "fileread"]
timestamp: 2026-09-30T20:38:13.089834+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Read the middle section of imgtagplus server.py, revealing SSE-based log forwarding to the browser, a restrictive security middleware with CSP and cross-origin request blocking, the static index route, and environment-driven FFSA/sandbox configuration. This establishes how logs stream to the frontend and how the server hardens its HTTP responses.

## Facts
- Read lines 140-199 of 580 from /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
- _drain_queue() discards queued SSE events so a new job starts with a clean stream
- SSEQueueHandler(logging.Handler) formats log records and enqueues them as SSE log events for the browser
- add_security_headers middleware blocks cross-origin POST/PUT/DELETE unless origin is localhost/127.0.0.1, then sets X-Frame-Options DENY, X-Content-Type-Options nosniff, Referrer-Policy no-referrer, and a restrictive CSP
- GET / serves static index.html from static_dir, returning 404 if missing
- FFSA_ENABLED is true when IMGTAGPLUS_FFSA env var equals "1"; SANDBOX_ROOT defaults to server.py's parent /sandbox and is created with mkdir(exist_ok=True)
- sse_handler is attached to the "imgtagplus" logger at INFO level with a "%(message)s" formatter

## Concepts
- Server-Sent Events (SSE)
- logging handler
- security middleware / CSP
- FastAPI middleware

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
