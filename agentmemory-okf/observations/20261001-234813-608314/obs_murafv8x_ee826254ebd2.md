---
type: CommandRun
title: Round-trip verify test: 2 failures remain
description: Provenance and override failures in rescan flow
resource: agentmemory://observation/obs_murafv8x_ee826254ebd2
tags: ["provenance preservation", "override resolution", "rescan round-trip", "commandrun"]
timestamp: 2026-10-02T18:20:03.438329+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

The round-trip verification script exercises confirm/rescan/artifact-regeneration cycles. Two failures remain: set_at_utc timestamp is dropped on rescan despite confirmed_by and key surviving, and an override value does not take precedence over the derived value. Both indicate incomplete provenance preservation and override resolution logic.

## Facts
- Test command: cd /Users/davec/Desktop/DXF/imgtagplus-fork && .venv/bin/python /tmp/verify_fix_roundtrip.py
- Result: 2 of 4 test sections failed
- Failure 1: set_at_utc not preserved across rescan (confirmed_by and key preserved, but set_at_utc dropped)
- Failure 2: override does not win over derived value (final effective process = PROFILE_CUT but test expected override to win)
- Passing: confirm accepted (200), confirmed_by still 'user', key preserved, untouched derived axis not in user_tags
- Passing: unrelated edit accepted (200), artifact still lists process as confirmed, effective value is user's PROFILE_CUT, effective source is user_confirmed
- Passing: stale unvetted record purged (user_tags.process = null)
- Passing: deleted axis stays deleted (['process'])

## Concepts
- provenance preservation
- override resolution
- rescan round-trip

## Files
- `/tmp/verify_fix_roundtrip.py`

_Importance: 7 · Confidence: 1_
