---
type: CommandRun
title: Fork plan and corrected state for tag CRUD implementation
description: Terminal check of git status and kanban task comments for imgtagplus-fork
resource: agentmemory://observation/obs_muq1v5vc_5be21bbd8136
tags: ["DXF image tagging", "taxonomy classification", "sidecar JSON", "tag CRUD", "precedence rules", "CLIP vocabulary", "pytest baseline", "sandbox path safety", "commandrun"]
timestamp: 2026-10-01T21:32:14.324545+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 8
confidence: 1
---
# Summary

A terminal command checked git status and read kanban task comments, revealing a correction to comment #7 about implementing tag CRUD. It established that the fork /Users/davec/Desktop/DXF/imgtagplus-fork should receive the work, with 72 passing tests as the baseline and a detailed taxonomy and sidecar contract. This matters because the next run must edit rather than re-read and avoid regressing the existing suite.

## Facts
- Two checkouts: original /Users/davec/Desktop/DXF/imgtagplus (branch main, server.py 605 lines with uncommitted _assert_sandbox/SANDBOX_ROOT/FFSA, metadata.py 192 lines with FEEDBACK_NS and read/write_feedback_tags, no CATEGORY_TAXONOMY.md or CATEGORY_CONFIG.yaml, 30 uncommitted files) vs fork /Users/davec/Desktop/DXF/imgtagplus-fork (branch feature/classification, server.py 550 lines with no sandbox or feedback namespace, metadata.py 148 lines with no feedback namespace, taxonomy files committed 2f735fc, 15 uncommitted files).
- Decision: implement tag CRUD in the fork; sibling t_f8d7ce26 consumes feedback_for_future_scans from the fork; fork lacks FEEDBACK_NS/write_feedback_tags and _assert_sandbox, so persistence and path-safety must be added.
- Correction: tests/test_server_tagging.py is the existing 226-line passing suite (job lifecycle, security headers, SSE, browse, image records), not failing TDD tests; no CRUD tests exist and tests/test_tag_crud.py is to be created.
- tags.py is static CLIP vocabulary only with no TagsDB or precedence logic; tag CRUD is greenfield.
- Fork server.py endpoints: middleware 160, / 187, /api/browse 211, /api/images 245, /api/image 283, /api/models 305, /api/system 311, /api/status 317, /api/stop 323, /health 337, /api/tag 342, /api/stream 470, /api/logs/download 532; no tag-CRUD endpoints.
- conftest.py provides only sample_image (tmp_path/sample.jpg with fake bytes); tests instantiate TestClient(app) directly with no app or client fixture.
- Baseline: .venv/bin/python -m pytest -q in the fork gives 72 passed, 0 failed (Python 3.13); only a StarletteDeprecationWarning about httpx testclient; this is the regression bar.
- Contract: five orthogonal axes process, geometry_kind, material_family, machine_context, output_intent with per-axis value lists in CATEGORY_CONFIG.yaml; precedence is user_tags confirmed_by=user, user_overrides, user_tags confirmed_by=unvetted, then derived_tags.
- Sidecar JSON fields: file_hash, filename, derived_tags (per axis key/label/confidence), user_tags (per axis key/label/confirmed_by/set_at_utc), user_deletions, user_overrides (axis to old/new/reason), feedback_for_future_scans (similar_file_hash_pattern, user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc).
- Validation: user tags carry no confidence, derived tags carry confidence in [0,1] and no confirmed_by; confirmed_by in {user, taxonomy_owner} plus unvetted for user-added; empty classification is {} not UNCATEGORIZED; below 0.25 no derived process and other axes are suppressed; unknown format yields {}.
- Next run must start with edits in imgtagplus/tags.py: append CRUD layer with AXES, VALUE_LIST_BY_AXIS, TaxonomyError, validate_axis_key, validate_value_key, normalize_key (title/kebab/space to UPPER_SNAKE), label_for, and more (truncated).

## Concepts
- DXF image tagging
- taxonomy classification
- sidecar JSON
- tag CRUD
- precedence rules
- CLIP vocabulary
- pytest baseline
- sandbox path safety

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_tag_crud.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`
- `/Users/davec/Desktop/DXF/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/metadata.py`

_Importance: 8 · Confidence: 1_
