---
type: file_edit
title: Update get_active_session_id to use newest session activity
description: Patched /Users/davec/.hermes/scripts/kilo_usage.py
resource: agentmemory://observation/obs_mtyes2wb_669325b0629b
tags: ["Python", "SQLite read-only query", "session lease tracking", "activity-based focus detection", "cron session exclusion", "file_edit"]
timestamp: 2026-09-12T13:16:12.584051+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

The patch changed active-session detection from lease start-time sorting to SQLite last-activity ordering among live non-cron leases. This fixes focus detection when multiple desktop tabs share a PID and makes cron sessions lower priority unless they are the only live sessions.

## Facts
- Replaced the get_active_session_id implementation in /Users/davec/.hermes/scripts/kilo_usage.py.
- Old logic sorted live lease entries by started_at or updated_at descending and returned the first non-cron session, then the first live session, then _newest_session_from_db; this failed when multiple desktop tabs shared a PID and started_at did not change.
- New logic builds live_ids from runtime lease entries with a session_id and a live pid_alive process, then creates user_ids by excluding IDs starting with cron_.
- When user_ids is nonempty, it opens STATE_DB read-only through sqlite3.connect with file:{STATE_DB}?mode=ro and uri=True, timeout=5, then selects id from sessions where id is in the live user IDs and archived = 0, ordered by COALESCE(last_activity_at, started_at) DESC LIMIT 1.
- If the database read fails or returns no row, it falls back to the maximum lease started_at or updated_at for user_ids; if only live cron or other IDs exist, it still prefers a non-cron live ID before falling back to _newest_session_from_db.
- Patch reported success with lint status ok, and included a warning that the file had only been partially read before editing, so a full re-read is advised before further overwrites.

## Concepts
- Python
- SQLite read-only query
- session lease tracking
- activity-based focus detection
- cron session exclusion

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 6 · Confidence: 1_
