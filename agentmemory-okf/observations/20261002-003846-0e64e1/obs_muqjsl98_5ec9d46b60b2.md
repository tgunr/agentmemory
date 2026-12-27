---
type: file_edit
title: Update feedback docstring to skip derived axes and drop unvetted tags
description: imgtagplus/app.py docstring revised for rescan feedback persistence
resource: agentmemory://observation/obs_muqjsl98_5ec9d46b60b2
tags: ["human feedback persistence", "derived tags", "user tags", "image rescan", "file_edit"]
timestamp: 2026-10-02T05:54:07.385179+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

A patch updated the docstring describing how persisted human feedback is honored during image rescans. The change prevents derived machine-guess axes from being promoted into user_tags and eliminates stale user_unvetted records that previously outranked fresh analyzer output indefinitely. Only confirmed and overridden axes asserted by the feedback artifact are now re-asserted as user tags or override records.

## Facts
- Modified docstring in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Old behavior: persisted surviving derived_tags as unvetted user tags that outrank fresh derived guesses
- New behavior: persists only human-input axes (user_confirmed, user_override) from feedback artifact
- Pure derived axes are skipped and never promoted into user_tags
- user_unvetted records are dropped because they were written by an earlier bug and would outrank fresh analyzer output forever
- Failures in this function never abort a scan; XMP sidecar remains the primary artifact

## Concepts
- human feedback persistence
- derived tags
- user tags
- image rescan

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
