---
type: CommandRun
title: Reviewed sidecar feedback persistence and write_tag_sidecar implementation
description: imgtagplus-fork project, terminal command viewing app.py and metadata.py
resource: agentmemory://observation/obs_muqmwv1w_bf9ebe6fb1da
tags: ["sidecar feedback persistence", "atomic file write", "taxonomy tag overrides", "read-modify-write merge", "commandrun"]
timestamp: 2026-10-02T07:21:25.554470+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The command inspected the feedback reconciliation logic in imgtagplus/app.py and the atomic sidecar writer in imgtagplus/metadata.py. The system cleans up unvetted tag leftovers, applies user feedback from scan artifacts to restore confirmed tags or overrides, and persists changes atomically with merge semantics to preserve unknown keys.

## Facts
- Code purges stale_unvetted user tags (confirmed_by == "unvetted") left by pre-fix stamper before they outrank fresh analyzer output
- Feedback artifacts with derived_tags can restore user_confirmed tags into user_tags and create user_overrides via make_override
- write_tag_sidecar performs atomic writes using temp file + os.replace to prevent truncation on crash
- write_tag_sidecar defaults to merge=True, doing read-modify-write so unknown keys in existing sidecar survive
- Sidecar writes always set schema_version: 1 and include filename and file_hash
- Feedback application validates axis keys via validate_axis_key and skips TaxonomyError axes

## Concepts
- sidecar feedback persistence
- atomic file write
- taxonomy tag overrides
- read-modify-write merge

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
