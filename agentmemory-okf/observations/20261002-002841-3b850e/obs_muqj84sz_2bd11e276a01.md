---
type: task
title: Fix _refresh_scan_feedback demoting user-confirmed tags
description: Kanban task t_9d07b2ef on branch feature/classification, base commit 44d8d12
resource: agentmemory://observation/obs_muqj84sz_2bd11e276a01
tags: ["tag state persistence", "user-confirmed tags", "feedback artifact regeneration", "_refresh_scan_feedback", "task"]
timestamp: 2026-10-02T05:38:12.945734+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

A kanban task was created to fix _refresh_scan_feedback in imgtagplus/app.py, which currently demotes user-confirmed tags to unvetted on rescan, destroying provenance (confirmed_by and set_at_utc) and eventually losing the user's confirmation entirely after artifact regeneration. The function also pollutes user_tags with untouched derived guesses. Required fixes: preserve user-confirmed and overridden axes, avoid stamping pure derived_tags into user_tags, keep deletions sticky and confirmations outranking derived guesses, plus add three regression tests.

## Facts
- Task ID: t_9d07b2ef, status ready, created via kanban_create; parent task t_78016498
- Bug in _refresh_scan_feedback (imgtagplus/app.py:70-82) overwrites user-confirmed tags (confirmed_by: "user") with "unvetted" and drops set_at_utc on rescan
- After artifact regeneration, unvetted records are dropped from user_confirmed_axes, so the user's confirmed value is lost on the next rescan
- Untouched derived guesses are incorrectly stamped into user_tags as unvetted, polluting the human-input store
- Required fixes: preserve axes with confirmed_by: "user" or covered by user_overrides; do not stamp pure derived_tags into user_tags; keep deletions sticky and confirmations outranking derived guesses
- Regression tests required: (a) confirmed record's confirmed_by/set_at_utc unchanged after refresh; (b) confirmed value still effective with source: user_confirmed after confirm→rescan→artifact regen→rescan; (c) untouched derived axes absent from user_tags after rescan
- Repro scripts: probe_c4_c5.py and probe_pollution.py; test suite: .venv/bin/python -m pytest -o addopts="" -q (108 passing before change)

## Concepts
- tag state persistence
- user-confirmed tags
- feedback artifact regeneration
- _refresh_scan_feedback

## Files
- `imgtagplus/app.py`

_Importance: 7 · Confidence: 1_
