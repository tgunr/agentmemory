---
type: FileRead
title: Read imgtagplus tag CRUD test file (truncated at line 80)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqjamvc_18f8dc8c3ca5
tags: ["test suite", "FastAPI TestClient", "tag sidecar persistence", "taxonomy precedence order", "feedback artifact", "DXF imgtagplus-fork", "fileread"]
timestamp: 2026-10-02T05:40:09.668851+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of test_tag_crud.py, a pytest suite for the imgtagplus tag API. It documents coverage of the taxonomy contract including tag CRUD via HTTP, sidecar persistence across restart, 4-level precedence order, derivation preservation, and feedback artifacts consumed by similar-file scans. The file was truncated, so remaining tests (lines 81-370) were not observed.

## Facts
- File has 370 lines total; read showed lines 1-80 before truncation
- Tests cover CRUD, persistence, precedence, and scan-time-feedback for the tag HTTP API per CATEGORY_TAXONOMY.md
- AXES defined as process, geometry_kind, material_family, machine_context, output_intent
- Fixtures: client (TestClient app), image (fake JPEG in tmp_path)
- Helpers: _derive writes derived_tags to sidecar, _get calls /api/tags, _put calls /api/tags/{route}
- Imports from imgtagplus.metadata, imgtagplus.server, imgtagplus.tags including merge_tags, build_feedback_artifact, apply_feedback_at_scan
- First visible test: test_taxonomy_lists_all_five_axes at line 78

## Concepts
- test suite
- FastAPI TestClient
- tag sidecar persistence
- taxonomy precedence order
- feedback artifact
- DXF imgtagplus-fork

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 4 · Confidence: 1_
