---
type: FileRead
title: Read FastAPI browse and images endpoints in server.py
description: Lines 230-294 of 776 in /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py
resource: agentmemory://observation/obs_muwpqrg8_9e3a8fc31007
tags: ["FastAPI endpoints", "directory browsing API", "rate limiting", "image gallery API", "filesystem sandboxing", "fileread"]
timestamp: 2026-10-06T13:27:16.853631+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus/server.py revealing two FastAPI endpoints for directory browsing and image listing. The browse endpoint allows unrestricted filesystem navigation from the user's home directory with no sandboxing, while the images endpoint provides paginated image scanning for a gallery viewer. Both endpoints share rate limiting logic of 100 requests per client IP.

## Facts
- GET /api/browse lists visible directories for file picker, defaults to Path.home(), rate limit 100/IP, skips hidden files, returns parent ".." unless at home/root, sandbox: False
- GET /api/images lists images for gallery/lightbox viewer, requires path param, pagination with offset/limit capped at 120, uses scan() and _serialize_image_record()
- File is 776 lines total, 29043 bytes, read was truncated at line 294

## Concepts
- FastAPI endpoints
- directory browsing API
- rate limiting
- image gallery API
- filesystem sandboxing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
