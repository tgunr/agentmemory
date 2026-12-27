---
type: CommandRun
title: Tail task_comments.txt reveals imgtagplus tagging implementation plan
description: Ran `tail -40 /tmp/task_comments.txt` showing design notes and pending implementation steps
resource: agentmemory://observation/obs_muq3so7p_e544a8fd878c
tags: ["tag CRUD", "taxonomy precedence merge", "sidecar JSON persistence", "imgtagplus", "feedback_for_future_scans", "commandrun"]
timestamp: 2026-10-01T22:26:17.362068+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 7
confidence: 1
---
# Summary

Reviewed the tail of task_comments.txt, which captures architectural decisions and an implementation plan for adding tag CRUD to an imgtagplus fork. The notes establish taxonomy axes, a 4-level tag precedence merge, sidecar JSON persistence rules, and a baseline test suite of 72 passing tests that must not regress.

## Facts
- Decision: implement tagging in the fork; parents committed to fork, original left untouched; taxonomy contract files exist only in fork
- Baseline: `.venv/bin/python -m pytest -q` in fork = 72 passed, 0 failed (Python 3.13)
- 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Precedence order: user_tags confirmed_by user > user_overrides > user_tags unvetted > derived_tags
- Sidecar JSON fields: file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Validation: user tags carry no confidence; derived tags carry confidence ∈ [0,1] and no confirmed_by; below threshold 0.25 suppresses derived process
- Implementation plan: add CRUD to imgtagplus/tags.py, sidecar persistence to imgtagplus/metadata.py, tag CRUD endpoints to imgtagplus/server.py
- Fork lacks write_feedback_tags/FEEDBACK_NS/_assert_sandbox; must add own persistence and path-safety

## Concepts
- tag CRUD
- taxonomy precedence merge
- sidecar JSON persistence
- imgtagplus
- feedback_for_future_scans

## Files
- `/tmp/task_comments.txt`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`

_Importance: 7 · Confidence: 1_
