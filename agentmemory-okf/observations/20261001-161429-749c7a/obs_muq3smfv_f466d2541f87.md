---
type: FileRead
title: Task comments verified implementation state
description: Corrected checkout and baseline details for imgtagplus implementation
resource: agentmemory://observation/obs_muq3smfv_f466d2541f87
tags: ["fork workflow", "TDD", "taxonomy contract", "tag precedence", "FastAPI endpoints", "fileread"]
timestamp: 2026-10-01T22:26:15.041984+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 7
confidence: 1
---
# Summary

The comments correct earlier assumptions: implementation belongs in the fork, not the original checkout, and several expected components do not yet exist there. The verified baseline is 72 passing tests, with greenfield work needed for tag CRUD, persistence, precedence, scan-sink wiring, and new CRUD tests.

## Facts
- Two checkouts: original /Users/davec/Desktop/DXF/imgtagplus on main (server.py 605 lines, has sandbox and feedback namespace code); fork /Users/davec/Desktop/DXF/imgtagplus-fork on feature/classification (server.py 550 lines, lacks sandbox and feedback namespace code).
- CATEGORY_TAXONOMY.md and CATEGORY_CONFIG.yaml exist only in the fork; taxonomy contract includes 5 axes: process, geometry_kind, material_family, machine_context, output_intent.
- Decision is to implement in the fork; the fork lacks write_feedback_tags/FEEDBACK_NS and _assert_sandbox, so persistence and path safety must be added.
- tests/test_server_tagging.py is an existing passing 226-line suite; no CRUD tests exist yet, and new tests/test_tag_crud.py must be written.
- tags.py currently contains only static CLIP vocabulary, with no TagsDB or precedence logic; CRUD and precedence are greenfield.
- Fork server.py endpoints include middleware 160, / 187, /api/browse 211, /api/images 245, /api/image 283, /api/models 305, /api/system 311, /api/status 317, /api/stop 323, /health 337, /api/tag 342, /api/stream 470, and /api/logs/download 532.
- conftest.py provides only sample_image; tests build TestClient(app) directly because no app/client fixture exists.
- Fork baseline is 72 passed, 0 failed on Python 3.13 with pytest; this must not regress.
- Current kanban card is t_5dcb6595; sibling t_f8d7ce26 consumes feedback_for_future_scans produced by this task.
- The displayed excerpt ends mid-sentence while listing contract essentials.

## Concepts
- fork workflow
- TDD
- taxonomy contract
- tag precedence
- FastAPI endpoints

## Files
- `/tmp/task_comments.txt`

_Importance: 7 · Confidence: 1_
