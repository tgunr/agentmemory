---
type: FileRead
title: Read tag CRUD test file header and fixtures
description: First 70 of 370 lines of tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqirhy1_a4a82c8b2d62
tags: ["pytest fixtures", "FastAPI TestClient", "tag sidecar persistence", "tag taxonomy axes", "CRUD API tests", "precedence order", "derived tags vs user tags", "feedback artifact at scan time", "fileread"]
timestamp: 2026-10-02T05:25:16.821881+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Read the opening portion of the tag CRUD test suite to understand the taxonomy API contract and available test helpers. The tests define five tag axes, sidecar-based persistence semantics (no in-memory carry-over across restart), a 4-level precedence order, and feedback artifacts for similar-file scans — key architectural details for any tag-related change.

## Facts
- File is 370 lines / 14166 bytes; read was truncated at line 70 with hint to use offset=71.
- Tests cover the taxonomy contract in CATEGORY_TAXONOMY.md: add/modify/delete derived and user tags via HTTP API, validation of axis names/value keys/asset identifiers, persistence across a "restart" (fresh sidecar read, no in-memory carry-over), the 4-level precedence order, derivations retained when a human edits an axis, and the feedback artifact consumed by downstream similar-file scans.
- Imports from imgtagplus.metadata: compute_file_hash, read_tag_sidecar, tag_sidecar_path_for_image; from imgtagplus.server: app, _tag_view; from imgtagplus.tags: apply_feedback_at_scan, build_feedback_artifact, merge_sidecar, merge_tags, normalize_key.
- AXES tuple: ("process", "geometry_kind", "material_family", "machine_context", "output_intent").
- Helper _derive(sidecar) writes derived_tags directly to the sidecar via write_tag_sidecar(sidecar["path"], derived_tags=sidecar["derived"]) then returns read_tag_sidecar.
- Fixtures: client() returns TestClient(app); image() writes a fake non-empty JPEG at tmp_path/"part.jpg" (bytes b"\xff\xd8\xff\xe0" + b"pixel-data"*32) so hashing and stat() work.
- Helpers _get (GET /api/tags?path=...) asserts 200 and returns json()["tags"]; _put(client, route, image, **body) builds payload {"path": str(image), **body}.
- Uses pytest and fastapi.testclient.TestClient; module has "from __future__ import annotations".

## Concepts
- pytest fixtures
- FastAPI TestClient
- tag sidecar persistence
- tag taxonomy axes
- CRUD API tests
- precedence order
- derived tags vs user tags
- feedback artifact at scan time

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 4 · Confidence: 1_
