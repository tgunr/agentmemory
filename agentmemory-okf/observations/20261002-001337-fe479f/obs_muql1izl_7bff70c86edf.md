---
type: file_edit
title: Fix feedback stamper: stop promoting derived guesses into user_tags
description: imgtagplus/app.py feedback persistence logic corrected
resource: agentmemory://observation/obs_muql1izl_7bff70c86edf
tags: ["tag persistence", "derived tags", "user overrides", "feedback artifact", "unvetted cleanup", "file_edit"]
timestamp: 2026-10-02T06:29:03.965877+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 7
confidence: 1
---
# Summary

The feedback stamper in app.py was incorrectly promoting derived tags into user_tags as unvetted records, causing stale machine guesses to permanently outrank fresh analyzer output. The fix restricts persistence to genuine human input (user_confirmed and user_override), skips pure derived axes, and purges any leftover unvetted records. Corresponding tests added in test_tag_crud.py.

## Facts
- imgtagplus/app.py changed 82 lines; tests/test_tag_crud.py added 135 lines
- Feedback artifact now only persists user_confirmed axes as confirmed_by "user" user tags and user_override axes as override records
- Pure derived axes are skipped; machine guesses remain served from derived_tags only
- user_unvetted records are purged, including stale leftovers from pre-fix stamper, even without a feedback artifact
- Pre-fix bug wrote unvetted user tags that outranked fresh analyzer output forever

## Concepts
- tag persistence
- derived tags
- user overrides
- feedback artifact
- unvetted cleanup

## Files
- `imgtagplus/app.py`
- `tests/test_tag_crud.py`

_Importance: 7 · Confidence: 1_
