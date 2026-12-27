---
type: CommandRun
title: Git diff reveals feedback artifact fix in imgtagplus/app.py
description: Ran git diff on imgtagplus/app.py in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqlgtb8_d37c8a576760
tags: ["XMP sidecar metadata", "feedback artifact", "user tags vs derived tags", "imgtagplus", "commandrun"]
timestamp: 2026-10-02T06:40:57.185500+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

A git diff was run on imgtagplus/app.py showing a bug fix to _refresh_scan_feedback. The function now only re-asserts human-input axes from the feedback artifact (user_confirmed and user_override), skips pure derived tags, and purges stale unvetted user-tag leftovers that the old stamper wrote. This prevents machine guesses from being promoted to user tags and blocking fresh analyzer output.

## Facts
- Modified function: _refresh_scan_feedback in imgtagplus/app.py
- Added import of make_override from imgtagplus.tags
- New logic purges stale user_tags with confirmed_by: "unvetted" even without a feedback artifact
- Only feedback sources user_confirmed (→ confirmed_by: "user") and user_override (→ override record) are persisted
- Pure derived axes are skipped and never promoted into user_tags
- Old behavior wrote all resolved axes as confirmed_by: "unvetted", outranking fresh analyzer output forever

## Concepts
- XMP sidecar metadata
- feedback artifact
- user tags vs derived tags
- imgtagplus

## Files
- `imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
