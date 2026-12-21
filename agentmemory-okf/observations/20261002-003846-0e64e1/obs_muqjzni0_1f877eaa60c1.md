---
type: file_edit
title: Patch feedback persistence logic to purge unvetted tags
description: imgtagplus/app.py - modified tag sidecar feedback handling
resource: agentmemory://observation/obs_muqjzni0_1f877eaa60c1
tags: ["tag sidecar persistence", "user tag purging", "feedback application", "Python patch", "file_edit"]
timestamp: 2026-10-02T05:59:36.885298+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The patch restructured the feedback application flow in app.py to purge stale unvetted user tags left by a previous stamper version, ensuring they don't outrank fresh analyzer output. It also changed the early-exit logic so the sidecar is rewritten whenever unvetted tags are purged, even without a feedback artifact present.

## Facts
- File modified: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Moved user_tags and overrides loading before feedback/derived check
- Added purge loop deleting user_tags entries where confirmed_by == "unvetted"
- Early return now only triggers when no changes detected, not when feedback or derived_tags missing
- Added changed flag to track whether sidecar rewrite is needed
- Patch applied successfully via patch tool

## Concepts
- tag sidecar persistence
- user tag purging
- feedback application
- Python patch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
