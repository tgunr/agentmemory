---
type: CommandRun
title: Grep results for user_tags and refresh_scan_feedback in test_tag_crud.py
description: Ran in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqj9irk_93166ed389d7
tags: ["user_tags", "_refresh_scan_feedback", "test_tag_crud", "pytest", "commandrun"]
timestamp: 2026-10-02T05:39:17.693561+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The command searched tests/test_tag_crud.py for references to user_tags and _refresh_scan_feedback, revealing test coverage for user tag persistence across fresh reads and the scan feedback refresh mechanism. This indicates the codebase tests that user-confirmed tags survive re-reading images and that _refresh_scan_feedback is used to update scan state.

## Facts
- user_tags appears at lines 185, 194, 204, 252, 315 in tests/test_tag_crud.py
- test_user_tags_survive_fresh_read function defined at line 238
- _refresh_scan_feedback imported from imgtagplus.app at line 351 and called at line 363
- user_tags values include process keys POCKET_MILL, PROFILE_CUT, DRILL, ENGRAVE with confirmed_by of "user" or "unvetted"
- .venv/bin/python exists in the project directory

## Concepts
- user_tags
- _refresh_scan_feedback
- test_tag_crud
- pytest

## Files
- `tests/test_tag_crud.py`
- `.venv/bin/python`

_Importance: 5 · Confidence: 1_
