---
type: Search
title: Grep tests for unvetted precedence and scan feedback refresh
description: Inspect existing tag precedence/sidecar/feedback tests in tests/test_tag_crud.py
resource: agentmemory://observation/obs_muqjpjbc_2380daac87c1
tags: ["tag precedence", "unvetted tags", "sidecar metadata", "XMP tags", "pytest fixtures", "feedback artifact", "scan feedback refresh", "search"]
timestamp: 2026-10-02T05:51:44.901714+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

Searched tests for "unvetted" and "_refresh_scan_feedback" to understand the tag precedence contract and feedback-refresh test coverage. The contract is user_confirmed > override > unvetted > derived, with unvetted tags yielding source "user_unvetted". Also reviewed sidecar persistence guarantees (owned keys, unknown-key preservation, derived tag retention, XMP non-clobbering) and the feedback_for_future_scans artifact structure.

## Facts
- Repo path: /Users/davec/Desktop/DXF/imgtagplus-fork; search targeted tests/*.py
- Tag precedence contract documented at tests/test_tag_crud.py:179 as user_confirmed > override > unvetted > derived
- test_override_beats_unvetted_but_loses_to_confirmed (line 191) uses user_tags={"process": {"key": "PROFILE_CUT", "confirmed_by": "unvetted"}}
- test_unvetted_beats_derived (line 201) uses user_tags={"process": {"key": "DRILL", "confirmed_by": "unvetted"}} and expects merged["process"]["source"] == "user_unvetted"
- test_tag_crud.py:351 imports _refresh_scan_feedback from imgtagplus.app and calls it at line 363 on image
- Sidecar JSON must own keys: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- test_unknown_sidecar_keys_are_preserved: custom_plugin_key {"keep": "me"} survives tag writes
- test_user_edit_does_not_lose_derived_tags: writing material_family=WOOD preserves derived process=PROFILE_CUT (confidence 0.8)
- test_xmp_tags_are_not_clobbered: existing XMP keyword "ExistingKeyword" persists after PUT process=ENGRAVE
- test_feedback_artifact_records_human_actions: confirmed geometry_kind=OPEN_CONTOUR recorded in user_confirmed_axes; deleted material_family in user_deleted_axes; artifact includes similar_file_hash_pattern and applied_at_utc
- test_feedback_hash_pattern_is_prefix_bucketed calls build_feedback_artifact(file_hash="a1b2c3d4e5f6", ...)
- Tests use pytest fixtures client: TestClient and image: Path, plus _put(client, "user"/"delete", image, axis=..., key=...)
- Helpers referenced: tag_sidecar_path_for_image, write_tag_sidecar, read_tag_sidecar, write_xmp, read_xmp_tags, _tag_view

## Concepts
- tag precedence
- unvetted tags
- sidecar metadata
- XMP tags
- pytest fixtures
- feedback artifact
- scan feedback refresh

## Files
- `tests/test_tag_crud.py`
- `imgtagplus/app.py`
- `imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
