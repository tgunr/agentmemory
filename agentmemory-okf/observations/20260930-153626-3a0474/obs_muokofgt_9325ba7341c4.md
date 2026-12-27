---
type: file_edit
title: Updated CSRF origin checking docs in ARCHITECTURE.md
description: Security policy description broadened from localhost-only to loopback plus same-origin
resource: agentmemory://observation/obs_muokofgt_9325ba7341c4
tags: ["CSRF origin checking", "same-origin policy", "documentation update", "file_edit"]
timestamp: 2026-09-30T20:43:20.521158+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

A documentation patch relaxed the described CSRF origin validation rule in ARCHITECTURE.md, changing the accepted-origin set from strictly localhost/127.0.0.1 to loopback origins plus same-origin requests where the origin hostname matches the Host header, while foreign origins remain rejected. This clarifies the server's request validation layer for mutating HTTP methods.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/docs/ARCHITECTURE.md
- Old text: CSRF origin checking accepts only localhost/127.0.0.1 origins
- New text: accepts loopback origins and same-origin requests (origin hostname matching the Host header); rejects foreign origins
- Change applies to mutating requests: POST/PUT/DELETE
- Patch succeeded; lint skipped for .md files

## Concepts
- CSRF origin checking
- same-origin policy
- documentation update

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/ARCHITECTURE.md`

_Importance: 4 · Confidence: 1_
