---
type: task
title: Kanban comment #8: corrected implementation plan for fork-based tagging CRUD
description: Comment posted to task t_5dcb6595, comment_id 8
resource: agentmemory://observation/obs_muq0smvu_9bdad104c0b7
tags: ["taxonomy", "CRUD layer", "sidecar JSON", "fork vs original checkout", "precedence order", "validation rules", "task"]
timestamp: 2026-10-01T21:02:16.791285+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 7
confidence: 1
---
# Summary

A kanban comment was posted correcting previous misunderstandings about the project state. It establishes that implementation should occur in the fork checkout, not the original, because the taxonomy contract files and prior parent commits exist only there. The comment defines the data contract, validation rules, precedence order, and an implementation plan starting with tags.py CRUD layer, server.py endpoints, and tests/test_tag_crud.py, with a verified baseline of 72 passing tests that must not regress.

## Facts
- Two checkouts identified: original at /Users/davec/Desktop/DXF/imgtagplus (main branch, 605-line server.py with _assert_sandbox/SANDBOX_ROOT/FFSA) and fork at /Users/davec/Desktop/DXF/imgtagplus-fork (feature/classification branch, 550-line server.py without sandbox code)
- Decision: implement in the fork; taxonomy contract files CATEGORY_TAXONOMY.md and CATEGORY_CONFIG.yaml exist only there; fork lacks write_feedback_tags/FEEDBACK_NS and _assert_sandbox so custom persistence and path-safety must be added
- Existing test_server_tagging.py is a passing 226-line suite (job lifecycle, security headers, SSE, browse, image records); no CRUD tests exist; new file tests/test_tag_crud.py will be created
- conftest.py provides only sample_image fixture; no app/client fixture — tests build TestClient(app) directly
- Baseline verified: 72 passed, 0 failed with pytest in the fork (Python 3.13)
- Contract defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent with precedence: user_tags (confirmed_by: user) > user_overrides > user_tags (confirmed_by: unvetted) > derived_tags
- Sidecar JSON fields include file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans; empty classification is {}
- Validation: user tags carry no confidence; derived tags carry confidence ∈ [0,1] and no confirmed_by; below threshold 0.25 suppresses derived process and other axes

## Concepts
- taxonomy
- CRUD layer
- sidecar JSON
- fork vs original checkout
- precedence order
- validation rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `server.py`
- `metadata.py`
- `tags.py`
- `CATEGORY_TAXONOMY.md`
- `CATEGORY_CONFIG.yaml`
- `test_server_tagging.py`
- `tests/test_tag_crud.py`
- `conftest.py`

_Importance: 7 · Confidence: 1_
