---
type: CommandRun
title: Kanban task comment reveals imgtagplus tagging implementation plan
description: SQLite query on kanban.db task t_5dcb6595
resource: agentmemory://observation/obs_muq3lnz0_ff93b179e451
tags: ["tag taxonomy CRUD", "JSON sidecar persistence", "tag precedence merge logic", "REST API for image tags", "atomic file write", "feedback artifact", "commandrun"]
timestamp: 2026-10-01T22:20:50.457572+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 7
confidence: 1
---
# Summary

A terminal command extracted task comments from a kanban database, revealing a detailed implementation plan for an image tagging system (imgtagplus). The plan covers tag taxonomy CRUD, sidecar JSON persistence with atomic writes, tag merge precedence, REST API endpoints, and test requirements, with explicit scope boundaries around similar-file influence.

## Facts
- Queried /Users/davec/.hermes/kanban.db task_comments for task_id=t_5dcb6595 via sqlite3 CLI
- Output details imgtagplus tagging system: 4-level precedence merge_tags, JSON sidecar persistence, REST endpoints GET/PUT/DELETE /api/tags/{image_id}
- Validation rules: user_tags have no confidence; derived_tags have confidence ∈ [0,1] and no confirmed_by; confirmed_by ∈ {user, taxonomy_owner, unvetted}
- Sidecar JSON fields include file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Files to modify: imgtagplus/tags.py, imgtagplus/metadata.py, imgtagplus/server.py, new tests/test_tag_crud.py
- Test target: 72 + new tests, 0 failures via .venv/bin/python -m pytest -q
- Scope excludes similar-file influence (owned by task t_f8d7ce26); only emits feedback_for_future_scans artifact

## Concepts
- tag taxonomy CRUD
- JSON sidecar persistence
- tag precedence merge logic
- REST API for image tags
- atomic file write
- feedback artifact

## Files
- `/Users/davec/.hermes/kanban.db`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`
- `tests/test_tag_crud.py`

_Importance: 7 · Confidence: 1_
