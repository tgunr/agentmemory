---
type: FileRead
title: Scanner test suite
description: pytest tests for imgtagplus.scanner.scan covering single files, directories, recursion, and error cases
resource: agentmemory://observation/obs_mupvralp_1a78915f0ced
tags: ["pytest", "file scanning", "path filtering", "imgtagplus scanner", "fileread"]
timestamp: 2026-10-01T18:41:16.138652+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the scanner test module to understand the expected contract of imgtagplus.scanner.scan: accepting files or directories, optional recursive traversal, image-extension filtering, sorted resolved paths, and specific errors for non-image files and missing paths.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_scanner.py (51 lines)
- Imports scan from imgtagplus.scanner and uses tmp_path/sample_image fixtures
- test_scan_single_image_returns_resolved_path: scan(sample_image) returns [sample_image.resolve()]
- test_scan_directory_non_recursive_filters_and_sorts: scans tmp_path, filters to images (b.png, a.jpg), excludes nested/c.gif and notes.txt, returns sorted [a.jpg, b.png]
- test_scan_directory_recursive_includes_nested_images: recursive scan returns [nested/child.jpeg, root.webp] sorted
- test_scan_rejects_non_image_file: scan on readme.txt raises ValueError "Not a recognised image file"
- test_scan_missing_path_raises_file_not_found: scan on missing path raises FileNotFoundError "Input path does not exist"

## Concepts
- pytest
- file scanning
- path filtering
- imgtagplus scanner

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_scanner.py`

_Importance: 3 · Confidence: 1_
