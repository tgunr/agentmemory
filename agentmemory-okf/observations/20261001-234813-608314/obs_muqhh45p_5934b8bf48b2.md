---
type: CommandRun
title: Listed test functions in imgtagplus-fork test suite
description: Ran grep for 'def test_' in tests/test_server_tagging.py and tests/test_metadata.py
resource: agentmemory://observation/obs_muqhh45p_5934b8bf48b2
tags: ["pytest test discovery", "Python unit tests", "imgtagplus-fork", "commandrun"]
timestamp: 2026-10-02T04:49:12.779840+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 3
confidence: 1
---
# Summary

Executed a grep command to enumerate all test function definitions across two test files in the imgtagplus-fork project. This provides an inventory of existing test coverage for the tagging server API and XMP metadata read/write functionality, useful for understanding test scope before making changes.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- tests/test_server_tagging.py contains 10 test functions at lines 46, 57, 75, 92, 103, 115, 124, 137, 155, 184
- tests/test_metadata.py contains 9 test functions at lines 14, 26, 34, 42, 54, 81, 90, 94, 100
- Tagging server tests cover: invalid path handling, threshold/max tag clamping, manual accelerator, security headers, CSP external scripts, health endpoint, runtime status, done events on empty scan, worker crash, and worker nonzero return
- Metadata tests cover: XMP sidecar creation with escaped tags, merging vs overwriting existing tags, malformed XML handling, non-subject RDF li ignoring, XMP building with packet markers, sidecar path defaults, sorted tag reading, and missing sidecar handling
- Exit code: 0, no errors

## Concepts
- pytest test discovery
- Python unit tests
- imgtagplus-fork

## Files
- `tests/test_server_tagging.py`
- `tests/test_metadata.py`

_Importance: 3 · Confidence: 1_
