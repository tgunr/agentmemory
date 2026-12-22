---
type: FileRead
title: Read image server test file
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py
resource: agentmemory://observation/obs_mupudfw2_23e4f177f913
tags: ["pytest", "FastAPI TestClient", "sandbox path validation", "XMP metadata", "API endpoint testing", "fileread"]
timestamp: 2026-10-01T18:02:30.187870+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

Read the test suite for the imgtagplus image server API. The tests validate supported image filtering, XMP tag extraction, pagination parameters, sandbox boundary security, and content-type handling for image endpoints.

## Facts
- File contains pytest tests for imgtagplus.server FastAPI endpoints
- Tests cover image listing with tags, pagination offset/limit, sandbox path enforcement (403 for paths outside sandbox), and image file serving
- image_client fixture monkeypatches FFSA_ENABLED=False, SANDBOX_ROOT, and _check_rate_limit
- test_list_images_returns_supported_images_and_tags verifies XMP metadata tags and xmp_exists flags
- test_list_images_rejects_directory_outside_sandbox expects status 403 with detail "Access denied: path outside sandbox"
- Content was truncated at line 103 after test_get_image_file_rejects_non_image_paths

## Concepts
- pytest
- FastAPI TestClient
- sandbox path validation
- XMP metadata
- API endpoint testing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py`

_Importance: 5 · Confidence: 1_
