---
type: file_edit
title: Fix test image path to use work_dir
description: Patch updates photos_dir calculations in test_server_images.py
resource: agentmemory://observation/obs_mupv27ah_8dd62811f3ef
tags: ["pytest", "fixture path handling", "test image listing", "file_edit"]
timestamp: 2026-10-01T18:21:45.447020+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 2
confidence: 1
---
# Summary

A patch replaced sandbox_root with work_dir when constructing the photos directory in two image listing tests. This aligns the tests with the temporary working directory returned by the image_client fixture rather than the sandbox root. The edit applied successfully and lint passed.

## Facts
- Changed two occurrences of photos_dir assignment from sandbox_root / "photos" to work_dir / "photos" in /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py.
- The patch uses replace_all: true and reports success with an empty lint output.
- The affected tests are test_list_images_returns_supported_images_and_tags and test_list_images_supports_pagination.

## Concepts
- pytest
- fixture path handling
- test image listing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_images.py`

_Importance: 2 · Confidence: 1_
