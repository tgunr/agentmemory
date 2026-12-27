---
type: CommandRun
title: Failing test_scan_includes_vector_formats finds extra files
description: Ran pytest for scanner vector-format test; assertion shows doc.pdf and sibling.png included instead of part.dxf
resource: agentmemory://observation/obs_muwe7sm8_92949b294c5a
tags: ["pytest", "scanner extension filtering", "file suffix handling", "vector formats DXF SVG", "commandrun"]
timestamp: 2026-10-06T08:04:36.126414+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 6
confidence: 1
---
# Summary

The scanner test for vector formats failed because the scan returned doc.pdf and sibling.png in addition to the expected part.dxf, indicating the extension filter may be too permissive or the scan directory includes unrelated files. The grep output shows the extension set and suffix checks in imgtagplus/scanner.py, pointing to where the filtering logic needs inspection. This matters because the test defines the expected supported file behavior for the scanner.

## Facts
- Test test_scan_includes_vector_formats failed at tests/test_scanner.py:62 with AssertionError comparing expected list starting with .../part.dxf against actual list starting with .../doc.pdf
- Actual result contains one extra item: sibling.png; expected first item part.dxf but actual first item doc.pdf
- imgtagplus/scanner.py defines IMAGE_EXTENSIONS at line 21 and filters by suffix.lower() at lines 58, 60 (error "Not a recognised image file") and 74

## Concepts
- pytest
- scanner extension filtering
- file suffix handling
- vector formats DXF SVG

## Files
- `imgtagplus/scanner.py`
- `tests/test_scanner.py`

_Importance: 6 · Confidence: 1_
