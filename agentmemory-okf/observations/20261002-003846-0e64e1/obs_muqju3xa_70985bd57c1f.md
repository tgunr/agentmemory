---
type: CommandRun
title: Inspected tag CRUD tests for deletion and merge behavior
description: Repository imgtagplus-fork; focused on tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqju3xa_70985bd57c1f
tags: ["pytest", "FastAPI TestClient", "image tag sidecar", "scan feedback precedence", "API merge shape", "commandrun"]
timestamp: 2026-10-02T05:55:18.235364+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 3
confidence: 1
---
# Summary

The inspection confirmed the suite checks that a human axis deletion survives re-derivation and scan refresh, while derived scan feedback is passed through when no artifact exists. It also verifies the sidecar merge shape matches the tag API for user-set process tags.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork using tail, grep, and sed on tests/test_tag_crud.py.
- Test test_scan_time_feedback_without_artifact_passes_derived_through asserts apply_feedback_at_scan({}, derived)["process"]["key"] == "ENGRAVE".
- Test test_rescan_does_not_resurrect_deleted_axis deletes process via _put(client, "delete", image, axis="process"), re-adds derived ENGRAVE at confidence 0.95, calls _refresh_scan_feedback(image), and asserts _tag_view(image)["axes"].get("process") is None.
- Test test_merge_sidecar_shape_matches_api sets user tag process ENGRAVE and asserts merge_sidecar(read_tag_sidecar(image))["axes"]["process"]["key"] == "ENGRAVE".
- Helpers _get call GET /api/tags with path and return response.json()["tags"]; _put call PUT /api/tags/{route} with JSON containing path and body.
- Validation tests expect 404 for missing image and 400 for unknown axis, unknown value key, and empty key.
- Untouched image test expects axes == {} and file_hash == compute_file_hash(image).

## Concepts
- pytest
- FastAPI TestClient
- image tag sidecar
- scan feedback precedence
- API merge shape

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 3 · Confidence: 1_
