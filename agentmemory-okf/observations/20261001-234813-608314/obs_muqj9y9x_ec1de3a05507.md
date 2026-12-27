---
type: Notification
title: Prerequisite notice on derived_tags persistence for tag-CRUD card
description: Kanban comment for task t_f8d7ce26 in imgtagplus-fork, branch feature/classification
resource: agentmemory://observation/obs_muqj9y9x_ec1de3a05507
tags: ["derived tag persistence", "tag CRUD", "scan feedback refresh", "sidecar tag precedence", "similar file hash pattern", "pytest addopts override", "notification"]
timestamp: 2026-10-02T05:39:37.795287+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

A kanban comment flagged that derived_tags is never written by app.run, making the scan-time feedback mechanism inert until this card implements persistence. It also warned that fix t_9d07b2ef must land first, since its current behavior would demote and then lose human confirmations. The comment clarified scope boundaries for similar-file influence and documented sidecar keys, precedence, and the baseline suite.

## Facts
- No code path in app.run currently writes derived_tags into the sidecar, so the scan-time feedback path (app._refresh_scan_feedback then apply_feedback_at_scan) is inert in real scans until derived-tag persistence is wired.
- Fix task t_9d07b2ef is in flight and is a functional prerequisite; as shipped in commit 44d8d12, _refresh_scan_feedback rewrites every resolved axis into user_tags with confirmed_by "unvetted", demoting a human's confirmed record and losing confirmation after the next artifact regeneration so the analyzer guess wins.
- similar_file_hash_pattern hash-prefix bucketing (similar-file influence) was explicitly out of scope for t_5dcb6595, which only claimed the same-file rescan path, but the artifact field is populated and available.
- Sidecar keys are derived_tags, user_tags, user_overrides, user_deletions, feedback_for_future_scans, and file_hash.
- Four-level tag precedence is user_confirmed, then user_override, then user_unvetted, then derived.
- Work directory is /Users/davec/Desktop/DXF/imgtagplus-fork on branch feature/classification; this card's workspace_path was corrected to point there.
- Baseline test command is .venv/bin/python -m pytest -o addopts="" -q and yields 108 passing; the -o addopts="" override is required because pyproject.toml sets addopts to " -q".

## Concepts
- derived tag persistence
- tag CRUD
- scan feedback refresh
- sidecar tag precedence
- similar file hash pattern
- pytest addopts override

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 6 · Confidence: 1_
