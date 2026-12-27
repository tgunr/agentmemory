---
type: task
title: Fix _refresh_scan_feedback demoting user-confirmed tags to unvetted
description: kanban_show task t_9d07b2ef (status: done)
resource: agentmemory://observation/obs_muraeyia_3f6d5d072d27
tags: ["imgtagplus tag feedback refresh", "user_confirmed vs user_unvetted tag provenance", "_refresh_scan_feedback", "_save_tag_state", "CATEGORY_TAXONOMY.md distinguishability rule", "task"]
timestamp: 2026-10-02T18:19:21.007540+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

Task t_9d07b2ef was completed. It fixed a bug in imgtagplus/app.py where _refresh_scan_feedback unconditionally overwrote user-confirmed tag records with unvetted entries, destroying confirmation provenance (confirmed_by and set_at_utc) and eventually losing the user's confirmed value entirely on rescan. The fix preserves user-confirmed and overridden axes, avoids stamping pure derived_tags guesses into user_tags, and keeps deletions sticky. Regression tests were added to cover record preservation, confirm→rescan→regen→rescan persistence, and absence of untouched derived axes.

## Facts
- Task t_9d07b2ef on branch feature/classification, base commit 44d8d12, workspace /Users/davec/Desktop/DXF/imgtagplus-fork
- _refresh_scan_feedback (imgtagplus/app.py:70-82) rewrites every resolved axis into user_tags as confirmed_by: "unvetted", dropping set_at_utc and destroying confirmed provenance
- Consequence 1: user_tags.process record changes from {key: PROFILE_CUT, confirmed_by: user, set_at_utc: ...} to {key: PROFILE_CUT, confirmed_by: unvetted}, violating CATEGORY_TAXONOMY.md distinguishability rule
- Consequence 2: unvetted records are excluded from feedback_for_future_scans user_confirmed_axes by _save_tag_state, so a subsequent rescan lets analyzer guess (e.g. ENGRAVE, source: user_unvetted) overwrite the user's confirmed value
- The loop also stamps untouched pure derived_tags guesses (e.g. geometry_kind: TEXT_BLOCK) into user_tags as unvetted, polluting the human-input store
- Required changes: skip axes with existing confirmed_by: "user" or covered by user_overrides[axis]; do not stamp pure derived_tags axes into user_tags; keep deletions sticky and overrides/confirmations outranking derived guesses
- Regression tests required: (a) confirmed_by/set_at_utc unchanged after _refresh_scan_feedback; (b) confirm → rescan → unrelated API edit → rescan keeps confirmed value with source: user_confirmed; (c) untouched derived axes absent from user_tags after rescan
- Repro scripts probe_c4_c5.py and probe_pollution.py attached to parent task t_78016498; sidecar-only, no server needed
- Test suite: .venv/bin/python -m pytest -o addopts="" -q (108 passing before change)
- Out of scope: similar-file hash-prefix influence (t_f8d7ce26)

## Concepts
- imgtagplus tag feedback refresh
- user_confirmed vs user_unvetted tag provenance
- _refresh_scan_feedback
- _save_tag_state
- CATEGORY_TAXONOMY.md distinguishability rule

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 7 · Confidence: 1_
