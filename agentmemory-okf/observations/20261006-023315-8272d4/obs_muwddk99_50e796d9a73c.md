---
type: FileRead
title: Read tests/test_server_images.py
description: Image server API tests covering listing, pagination, sandbox access, and file serving
resource: agentmemory://observation/obs_muwddk99_50e796d9a73c
tags: ["FastAPI TestClient", "sandbox access control", "image metadata XMP", "API pagination", "fileread"]
timestamp: 2026-10-06T07:41:05.611285+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 3
confidence: 1
---
# Summary

Read the test suite for the server image endpoints. Tests cover listing supported images with metadata tags, pagination, sandbox boundary enforcement returning 403, and serving individual image files with proper content types. Useful for understanding expected API contract and security constraints.

## Facts
- File tests/test_server_images.py tests imgtagplus.server image endpoints using FastAPI TestClient
- Fixture image_client sets FFSA_ENABLED=False, SANDBOX_ROOT to tmp sandbox, and bypasses rate limiting
- GET /api/images lists supported images with tags, total, offset, limit, has_more, and xmp_exists fields
- Tags are returned sorted (e.g. ["landscape", "sunset"]) via write_xmp metadata helper
- Pagination supported via offset and limit query params; has_more indicates more results
- Paths outside sandbox return 403 with detail "Access denied: path outside sandbox"
- GET /api/image serves supported image files with correct content-type (image/jpeg)
- Non-image paths are rejected by /api/image endpoint

## Concepts
- FastAPI TestClient
- sandbox access control
- image metadata XMP
- API pagination

## Files
- `tests/test_server_images.py`

_Importance: 3 · Confidence: 1_
