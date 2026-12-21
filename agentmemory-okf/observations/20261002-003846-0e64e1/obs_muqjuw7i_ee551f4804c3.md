---
type: file_edit
title: Add rescan regression tests for tag provenance
description: Appended tests to tests/test_tag_crud.py covering scan feedback and user tags.
resource: agentmemory://observation/obs_muqjuw7i_ee551f4804c3
tags: ["imgtagplus", "sidecar metadata", "tag provenance", "scan feedback refresh", "regression tests", "pytest fixtures", "file_edit"]
timestamp: 2026-10-02T05:55:54.890952+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The patch extends tag CRUD tests with regression coverage for scan-time feedback re-derivation. It targets metadata sidecar behavior so confirmed and overridden axes are not demoted and analyzer guesses do not pollute user records.

## Facts
- Patch appends regression tests to /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py after test_merge_sidecar_shape_matches_api.
- New tests use pytest fixtures client: TestClient and image: Path and import _refresh_scan_feedback from imgtagplus.app and write_tag_sidecar from imgtagplus.metadata.
- New tests verify _refresh_scan_feedback preserves user_confirmed and user_override provenance and does not move derived tags into user_tags.
- test_rescan_preserves_user_confirmed_axis writes derived process ENGRAVE confidence 0.9, sets user process PROFILE_CUT, then re-derives ENGRAVE confidence 0.95 and asserts source is user_confirmed and confirmed_by is user.
- test_rescan_does_not_stamp_derived_axes_into_user_tags writes derived process ENGRAVE and material_family WOOD, sets user material_family WOOD, refreshes feedback, and asserts process remains absent from user_tags and source is derived.
- test_rescan_restamps_override_from_artifact writes derived process ENGRAVE, applies override process PROFILE_CUT with reason wrong process, re-derives ENGRAVE, refreshes feedback, and asserts source user_override, key PROFILE_CUT, and sidecar user_overrides process new PROFILE_CUT.
- Helper sidecar_overrides returns sidecar["user_overrides"].
- A further regression test named test_rescan_drops_stale_unvetted_tag is present near the end but its body was truncated in the tool output.

## Concepts
- imgtagplus
- sidecar metadata
- tag provenance
- scan feedback refresh
- regression tests
- pytest fixtures

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`

_Importance: 5 · Confidence: 1_
