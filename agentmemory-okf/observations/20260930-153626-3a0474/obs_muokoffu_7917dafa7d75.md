---
type: file_edit
title: Update origin validation policy in SPEC.md
description: POST/PUT/DELETE origin checks broadened from localhost-only to loopback and same-origin
resource: agentmemory://observation/obs_muokoffu_7917dafa7d75
tags: ["origin validation", "CORS", "HTTP 403", "same-origin policy", "file_edit"]
timestamp: 2026-09-30T20:43:20.483530+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

A patch modified the Security section of SPEC.md to relax origin validation for mutating requests. The previous rule only allowed localhost and 127.0.0.1; the new rule accepts any loopback origin and same-origin requests where the Origin hostname matches the Host header, rejecting foreign origins with HTTP 403.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/SPEC.md
- Old rule: only `localhost` and `127.0.0.1` origins accepted for POST, PUT, DELETE
- New rule: loopback origins and same-origin requests (origin hostname matching `Host` header) accepted; foreign origins rejected with HTTP 403
- Patch applied successfully; lint skipped for .md files

## Concepts
- origin validation
- CORS
- HTTP 403
- same-origin policy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/SPEC.md`

_Importance: 5 · Confidence: 1_
