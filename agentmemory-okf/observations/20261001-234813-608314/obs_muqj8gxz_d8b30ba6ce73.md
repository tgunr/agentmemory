---
type: task
title: Fix _refresh_scan_feedback demoting user-confirmed tags to unvetted
description: Kanban task t_9d07b2ef on branch feature/classification, base commit 44d8d12
resource: agentmemory://observation/obs_muqj8gxz_d8b30ba6ce73
tags: ["Python", "FastAPI TestClient", "tag confirmation provenance", "_refresh_scan_feedback", "user_tags", "user_overrides", "derived_tags", "regression tests", "task"]
timestamp: 2026-10-02T05:38:28.677292+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 8
confidence: 1
---
# Summary

The task fixes a regression where _refresh_scan_feedback overwrites user-confirmed tag provenance with unvetted, destroying confirmation across artifact regeneration and rescans. The fix must preserve user-confirmed and override records, avoid polluting user_tags with derived guesses, and add regression tests covering provenance preservation and end-to-end confirmation survival.

## Facts
- Bug is in _refresh_scan_feedback in imgtagplus/app.py lines 70-82: it resolves the persisted feedback artifact against freshly derived tags and writes every resolved axis into user_tags with confirmed_by "unvetted", dropping set_at_utc.
- A confirmed user record for axis process changes from confirmed_by "user" to "unvetted", violating CATEGORY_TAXONOMY.md's distinguishability rule between human input and analyzer output.
- Because the record becomes unvetted, _save_tag_state regenerates feedback_for_future_scans without that axis in user_confirmed_axes; a later rescan re-emits the analyzer guess (e.g. ENGRAVE with source user_unvetted), so the user's confirmed PROFILE_CUT is lost.
- The loop also stamps untouched plain derived guesses into user_tags as unvetted (e.g. geometry_kind TEXT_BLOCK), polluting the human-input store.
- Required fix: do not rewrite axes whose user_tags[axis] has confirmed_by "user" or covered by user_overrides[axis]; preserve those records and set_at_utc; do not stamp derived-only axes into user_tags; keep deletions sticky and overrides/confirmations outranking fresh derived guesses.
- Regression tests required: (a) confirmed confirmed_by and set_at_utc unchanged after _refresh_scan_feedback; (b) confirm to rescan to unrelated API edit causing artifact regen to rescan keeps confirmed value effective with source user_confirmed; (c) untouched derived axes absent from user_tags after rescan.
- Repro scripts probe_c4_c5.py and probe_pollution.py are attached to parent task t_78016498; minimal sequence is sidecar-only, no server needed.
- Test command: .venv/bin/python -m pytest -o addopts="" -q (108 passing before change; addopts="" needed because pyproject sets addopts " -q").
- Out of scope: similar-file hash-prefix influence (t_f8d7ce26).

## Concepts
- Python
- FastAPI TestClient
- tag confirmation provenance
- _refresh_scan_feedback
- user_tags
- user_overrides
- derived_tags
- regression tests

## Files
- `imgtagplus/app.py`

_Importance: 8 · Confidence: 1_
