---
type: FileRead
title: Read imgtagplus server image API tests
description: /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_images.py
resource: agentmemory://observation/obs_muvbvp5f_4c00ff3a328b
tags: ["FastAPI TestClient", "pytest fixtures", "sandbox path isolation", "XMP metadata", "fileread"]
timestamp: 2026-10-05T14:11:26.349327+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Read the test file for imgtagplus server image API endpoints. The tests verify image listing with tags/XMP metadata, pagination, sandbox boundary enforcement, image file serving, and rejection of non-image paths. Uses pytest fixtures with monkeypatched server settings and FastAPI TestClient.

## Facts
- Tests cover /api/images listing with pagination, sandbox path isolation (403 for outside paths), and /api/image file serving
- Fixture monkeypatches FFSA_ENABLED=False, SANDBOX_ROOT to tmp_path, and _check_rate_limit to always True
- Uses FastAPI TestClient and pytest with tmp_path sandbox directories
- Tests XMP tag writing/reading via write_xmp from imgtagplus.metadata
- Verifies supported image extensions (.jpg, .png) are listed while .txt is ignored
- File content was truncated after line 103

## Concepts
- FastAPI TestClient
- pytest fixtures
- sandbox path isolation
- XMP metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_images.py`

_Importance: 4 · Confidence: 1_
