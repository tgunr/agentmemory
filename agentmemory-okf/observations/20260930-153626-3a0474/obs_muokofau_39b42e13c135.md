---
type: file_edit
title: Update origin validation docs in API.md
description: Broadened accepted origins to include IPv6 loopback and same-origin/LAN clients
resource: agentmemory://observation/obs_muokofau_39b42e13c135
tags: ["origin validation", "CORS", "API documentation", "HTTP 403", "Host header", "file_edit"]
timestamp: 2026-09-30T20:43:20.306934+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

Documentation for origin validation on POST/PUT/DELETE requests was expanded to accept the IPv6 loopback address ::1 and same-origin requests from LAN clients, while still rejecting foreign Origin headers with HTTP 403.

## Facts
- File edited: /Users/davec/Desktop/DXF/imgtagplus/docs/API.md
- Old rule: Only localhost or 127.0.0.1 (any port) accepted; foreign Origin header receives HTTP 403
- New rule: Loopback origins (localhost, 127.0.0.1, ::1) and any origin whose hostname matches the Host header (same-origin, including LAN clients) are accepted; foreign Origin header receives HTTP 403
- Patch applied successfully; lint skipped for .md files

## Concepts
- origin validation
- CORS
- API documentation
- HTTP 403
- Host header

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`

_Importance: 4 · Confidence: 1_
