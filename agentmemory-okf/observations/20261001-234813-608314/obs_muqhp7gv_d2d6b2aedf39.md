---
type: FileRead
title: Read server.py API endpoints for axis override and tag deletion
description: imgtagplus fork server, lines 445-489 of 770
resource: agentmemory://observation/obs_muqhp7gv_d2d6b2aedf39
tags: ["FastAPI route handlers", "sidecar tag mutation pattern", "axis override and deletion API", "fileread"]
timestamp: 2026-10-02T04:55:30.316362+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus server.py showing two FastAPI PUT endpoints: put_override for overriding an axis value and delete_tag for deleting a tag. Both validate that the axis has a current value (400 otherwise), use a shared _mutate_tags helper with a mutate closure, and persist changes to the sidecar (user_overrides dict or user_deletions list). The read was truncated at line 489 of 770.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Function put_override at line 445 handles PUT /api/tags/override; body {path, axis, new, reason?}; raises HTTP 400 if axis has no current value
- put_override stores override record in sidecar["user_overrides"][axis] via make_override(axis, current key, new, reason)
- Function delete_tag at line 471 handles PUT /api/tags/delete; body {path, axis}; raises HTTP 400 if axis has no current value
- delete_tag appends axis to sidecar["user_deletions"] list to suppress re-derived tags at next scan
- Both endpoints use a mutate closure passed to _mutate_tags(request, body, mutate) helper
- File is 770 lines total, 28719 bytes; read was truncated at line 489

## Concepts
- FastAPI route handlers
- sidecar tag mutation pattern
- axis override and deletion API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
