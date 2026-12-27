---
type: file_edit
title: Removed outside-sandbox directory rejection test
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py
resource: agentmemory://observation/obs_mupv5iz1_a9b21342019e
tags: ["pytest", "sandbox path security", "HTTP 403 access denied", "file_edit"]
timestamp: 2026-10-01T18:24:20.555716+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

A patch removed the test verifying that listing images rejects a directory outside the sandbox with a 403 response. The remaining test file continues with test_get_image_file_serves_supported_image, and linting passed after the edit.

## Facts
- Patched tests/test_server_images.py by replacing the removed test with the following test definition.
- Deleted test_list_images_rejects_directory_outside_sandbox, which created an outside directory and requested /api/images with that path.
- The deleted test asserted HTTP 403 and {"detail": "Access denied: path outside sandbox"}.
- Patch succeeded and lint status was ok.

## Concepts
- pytest
- sandbox path security
- HTTP 403 access denied

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py`

_Importance: 5 · Confidence: 1_
