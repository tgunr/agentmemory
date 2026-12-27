---
type: FileRead
title: Read tests/test_server_images.py
description: FastAPI image endpoint tests with sandbox fixture
resource: agentmemory://observation/obs_mupuy5jt_95bf906b711e
tags: ["FastAPI TestClient", "sandbox path enforcement", "image metadata XMP", "pagination", "fileread"]
timestamp: 2026-10-01T18:18:36.562537+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

Inspected the image server test suite covering list and get image endpoints. Tests verify sandbox path enforcement, pagination, tag/xmp metadata, and content-type handling under a monkeypatched fixture.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py
- Imports pytest, fastapi.testclient.TestClient, imgtagplus.server, imgtagplus.metadata.write_xmp
- image_client fixture sets SANDBOX_ROOT to tmp_path/sandbox, disables FFSA_ENABLED, stubs _check_rate_limit
- test_list_images_returns_supported_images_and_tags: lists jpg/png, ignores txt, returns sorted names, tags sorted (landscape, sunset), xmp_exists flags
- test_list_images_supports_pagination: offset/limit params, total=3, has_more=True
- test_list_images_rejects_directory_outside_sandbox: returns 403 with detail "Access denied: path outside sandbox"
- test_get_image_file_serves_supported_image: GET /api/image returns bytes with content-type image/jpeg
- test_get_image_file_rejects_non_image_paths: rejects non-image files (truncated in view)

## Concepts
- FastAPI TestClient
- sandbox path enforcement
- image metadata XMP
- pagination

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py`

_Importance: 3 · Confidence: 1_
