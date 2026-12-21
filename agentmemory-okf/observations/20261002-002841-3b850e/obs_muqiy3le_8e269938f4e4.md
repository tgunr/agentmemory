---
type: FileRead
title: Read imgtagplus-fork test_tag_crud.py
description: Post-tool observation of reading /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqiy3le_8e269938f4e4
tags: ["pytest", "FastAPI TestClient", "tag CRUD API", "sidecar metadata persistence", "taxonomy axes", "precedence order", "fileread"]
timestamp: 2026-10-02T05:30:24.815659+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 3
confidence: 1
---
# Summary

Read the test file test_tag_crud.py in the imgtagplus-fork project. The file contains pytest tests covering the tag taxonomy contract, CRUD via HTTP API, validation, sidecar persistence, precedence ordering, derivation preservation, and feedback artifacts. The content was truncated after line ~105 but the structure and key test coverage are visible.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py
- Tool: read_file; hook: post_tool_call; timestamp: 2026-10-02T05:30:24.815659+00:00
- File tests CRUD, persistence, precedence, and scan-time-feedback for the tag API per CATEGORY_TAXONOMY.md
- Covers taxonomy: add/modify/delete derived and user tags via HTTP API; validation of axis names, value keys, asset identifiers; persistence across restart; 4-level precedence order; derivations preserved on human edit; feedback artifact for similar-file scans
- AXES tuple defined as ("process", "geometry_kind", "material_family", "machine_context", "output_intent")
- Imports pytest, fastapi.testclient.TestClient, imgtagplus.metadata, imgtagplus.server (app, _tag_view), imgtagplus.tags functions
- Tests use fixtures client (TestClient) and image (fake JPEG in tmp_path); helper functions _get and _put
- Visible tests include test_taxonomy_lists_all_five_axes, test_read_tags_on_untouched_image_is_empty, test_missing_image_returns_404, test_unknown_axis_returns_400, test_unknown_value_key_returns_400 (content truncated)

## Concepts
- pytest
- FastAPI TestClient
- tag CRUD API
- sidecar metadata persistence
- taxonomy axes
- precedence order

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 3 · Confidence: 1_
