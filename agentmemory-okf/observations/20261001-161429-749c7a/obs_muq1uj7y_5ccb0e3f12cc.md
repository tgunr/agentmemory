---
type: CommandRun
title: Inspect tags.py API surface and server.py sandbox removal diff
description: Grep of imgtagplus/tags.py definitions plus git diff of imgtagplus/server.py
resource: agentmemory://observation/obs_muq1uj7y_5ccb0e3f12cc
tags: ["taxonomy module API", "sandbox filesystem restriction", "FastAPI HTTPException 403", "git diff review", "environment flag gating", "commandrun"]
timestamp: 2026-10-01T21:31:44.969166+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

The agent inspected the public API of the taxonomy module and reviewed an uncommitted diff in server.py that strips the sandbox restriction layer. The change removes FFSA_ENABLED/SANDBOX_ROOT gating and the _assert_sandbox guard, making full filesystem browsing always enabled.

## Facts
- imgtagplus/tags.py exports: TAGS (line 24), _AXES (186), normalize_key (195), AXES (214), _AXIS_LOOKUP (217), VALUE_LIST_BY_AXIS (220), USER_CONFIRMED_BY (247), DERIVED_CONFIDENCE_THRESHOLD (250), FEEDBACK_HASH_PREFIX_LEN (253)
- tags.py classes/functions include TaxonomyError(ValueError) at 256, label_for, validate_axis_key, validate_value_key, validate_confidence, _utc_now_iso, make_derived_tag, make_user_tag, make_override, merge_tags, hash_prefix_pattern, build_feedback_artifact, apply_feedback_at_scan, iter_axis_values, taxonomy_summary
- USER_CONFIRMED_BY tuple contains "user", "taxonomy_owner", "unvetted"; DERIVED_CONFIDENCE_THRESHOLD is 0.25; FEEDBACK_HASH_PREFIX_LEN is 8
- server.py diff removes FFSA_ENABLED env flag (IMGTAGPLUS_FFSA), SANDBOX_ROOT (IMGTAGPLUS_SANDBOX_DIR, default imgtagplus/sandbox), and _assert_sandbox() helper
- browse_directory now defaults to Path.home() instead of SANDBOX_ROOT and always returns "sandbox": False
- Sandbox path validation removed from browse_directory (403 outside sandbox checks) and list_images (call to _assert_sandbox)
- git diff output was truncated after the list_images hunk

## Concepts
- taxonomy module API
- sandbox filesystem restriction
- FastAPI HTTPException 403
- git diff review
- environment flag gating

## Files
- `imgtagplus/tags.py`
- `imgtagplus/server.py`

_Importance: 6 · Confidence: 1_
