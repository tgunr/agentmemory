---
type: FileRead
title: Inspect make_override, app.py imports, and tag CRUD tests
description: Grep/sed over imgtagplus-tags fork to review override record builder and test contract
resource: agentmemory://observation/obs_muqjnmbq_d97f621e5423
tags: ["user override records", "taxonomy validation", "4-level precedence", "tag sidecar persistence", "FastAPI TestClient", "scan-time feedback artifact", "fileread"]
timestamp: 2026-10-02T05:50:15.490564+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

Reviewed the override-building helper and deletion-axis normalization in imgtagplus/tags.py, the dependency-surface of the app.py orchestrator, and the tag CRUD test suite that encodes the taxonomy contract. This establishes the shape of user-override records, the 4-level precedence rules, and the five canonical axes before any edits.

## Facts
- imgtagplus/tags.py line 375 defines make_override(axis, old, new, *, reason="", set_at_utc=None) -> dict[str, Any]
- make_override validates via validate_axis_key(axis) and validate_value_key(canonical_axis, new); old is normalized with normalize_key when not None
- Returned override record keys: old, new, reason (str coercion), set_at_utc (defaults to _utc_now_iso())
- imgtagplus/tags.py line 400 defines _deletion_axis(entry) which accepts a bare axis string or a {"axis", "key", "set_at_utc"} record and returns the canonical lowercase axis
- imgtagplus/app.py is the main orchestrator with run() called by the CLI; imports converter, metadata (compute_file_hash, read_tag_sidecar, write_tag_sidecar, write_xmp), monitor, profiler.AVAILABLE_MODELS, scanner.scan, and tags (TAGS, TaxonomyError, apply_feedback_at_scan, validate_axis_key)
- tests/test_tag_crud.py covers add/modify/delete of derived and user tags via HTTP API, axis/value/asset validation, persistence across restart via fresh sidecar read, 4-level precedence order, preservation of derivations on human edit, and feedback artifact for downstream similar-file scans
- Tests import app and _tag_view from imgtagplus.server, and apply_feedback_at_scan, build_feedback_artifact, merge_sidecar, merge_tags, normalize_key from imgtagplus.tags
- AXES constant = ("process", "geometry_kind", "material_family", "machine_context", "output_intent")
- _derive helper writes derived_tags directly to the sidecar via write_tag_sidecar then re-reads with read_tag_sidecar
- Taxonomy contract is documented in CATEGORY_TAXONOMY.md

## Concepts
- user override records
- taxonomy validation
- 4-level precedence
- tag sidecar persistence
- FastAPI TestClient
- scan-time feedback artifact

## Files
- `imgtagplus/tags.py`
- `imgtagplus/app.py`
- `tests/test_tag_crud.py`
- `CATEGORY_TAXONOMY.md`
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
