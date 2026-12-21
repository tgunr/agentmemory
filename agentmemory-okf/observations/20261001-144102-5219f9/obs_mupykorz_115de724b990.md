---
type: FileRead
title: Read imgtagplus server.py API routes
description: Lines 181-273 of FastAPI backend
resource: agentmemory://observation/obs_mupykorz_115de724b990
tags: ["FastAPI routes", "SSE logging handler", "XMP sidecar files", "API rate limiting", "fileread"]
timestamp: 2026-10-01T20:00:06.764111+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read portion of imgtagplus server.py showing logging SSE setup, the index route, image record serialization, and two API endpoints for directory browsing and image listing with rate limiting.

## Facts
- SSEQueueHandler configured for imgtagplus logger at INFO level
- GET / serves static index.html from static_dir
- _serialize_image_record builds image dicts including tags, XMP sidecar existence, mtime, and size
- GET /api/browse lists directories with rate limit 100, excludes dotfiles, supports parent navigation
- GET /api/images lists images with rate limit 100, offset/limit pagination (max limit 120), recursive option

## Concepts
- FastAPI routes
- SSE logging handler
- XMP sidecar files
- API rate limiting

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
