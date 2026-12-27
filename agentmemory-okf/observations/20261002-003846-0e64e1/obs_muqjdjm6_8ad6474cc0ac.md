---
type: discovery
title: Kanban task t_9d07b2ef: _refresh_scan_feedback demotes confirmed tags
description: Bug discovered via independent verification of commit 44d8d12
resource: agentmemory://observation/obs_muqjdjm6_8ad6474cc0ac
tags: ["_refresh_scan_feedback tag state merge logic", "user_tags vs derived_tags distinction", "confirmed_by provenance tracking", "feedback_for_future_scans artifact", "discovery"]
timestamp: 2026-10-02T05:42:25.420421+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 7
confidence: 1
---
# Summary

Retrieved kanban task t_9d07b2ef describing a regression where _refresh_scan_feedback in imgtagplus/app.py overwrites user-confirmed tag records with unvetted status, destroying confirmation provenance and causing confirmed values to be lost on subsequent rescans. The task specifies precise fixes and regression tests, with the branch and test suite identified for implementation.

## Facts
- Task ID: t_9d07b2ef, status: running, parent: t_78016498
- Bug in imgtagplus/app.py:70-82: _refresh_scan_feedback rewrites every resolved axis into user_tags as confirmed_by: "unvetted", dropping set_at_utc
- Consequence 1: human-confirmed provenance destroyed (user → unvetted) violating CATEGORY_TAXONOMY.md distinguishability rule
- Consequence 2: confirmation lost on next rescan because unvetted axes excluded from user_confirmed_axes in feedback_for_future_scans
- Side effect: untouched derived guesses (e.g. geometry_kind: TEXT_BLOCK) pollute user_tags as unvetted
- Required fix: skip axes with existing confirmed_by: "user" or covered by user_overrides; do not stamp pure derived_tags axes into user_tags
- Regression tests required: (a) confirmed record metadata unchanged after refresh; (b) confirm → rescan → artifact regen → rescan keeps source: user_confirmed; (c) untouched derived axes absent from user_tags
- Branch: feature/classification, base commit 44d8d12, workspace: /Users/davec/Desktop/DXF/imgtagplus-fork
- Test suite: .venv/bin/python -m pytest -o addopts="" -q, 108 passing before change
- Out of scope: similar-file hash-prefix influence (t_f8d7ce26)

## Concepts
- _refresh_scan_feedback tag state merge logic
- user_tags vs derived_tags distinction
- confirmed_by provenance tracking
- feedback_for_future_scans artifact

## Files
- `imgtagplus/app.py`
- `CATEGORY_TAXONOMY.md`

_Importance: 7 · Confidence: 1_
