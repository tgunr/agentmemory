---
type: FileRead
title: Read tests/test_scanner.py
description: Test suite for imgtagplus.scanner.scan
resource: agentmemory://observation/obs_muwdblz9_13c67a683691
tags: ["file scanning", "path resolution", "image extension filtering", "fileread"]
timestamp: 2026-10-06T07:39:34.529204+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

Tests define the expected behavior of the scan function: image filtering, sorting, recursion, and error handling for non-image and missing paths. Useful as specification when implementing or modifying scanner.py.

## Facts
- scan(path, recursive=False) returns sorted list of resolved image file paths
- Non-recursive scan filters by image extensions and sorts paths
- Recursive scan includes nested image files
- Non-image file raises ValueError matching "Not a recognised image file"
- Missing path raises FileNotFoundError matching "Input path does not exist"
- Single image path returns [path.resolve()]

## Concepts
- file scanning
- path resolution
- image extension filtering

## Files
- `tests/test_scanner.py`

_Importance: 4 · Confidence: 1_
