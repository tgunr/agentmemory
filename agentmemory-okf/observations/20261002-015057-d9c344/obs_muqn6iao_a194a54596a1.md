---
type: CommandRun
title: Inspect scan feedback functions and tags feedback API
description: Located feedback-related entry points in app.py and tags.py
resource: agentmemory://observation/obs_muqn6iao_a194a54596a1
tags: ["scan feedback", "XMP sidecar", "human feedback", "user tags", "derived tags", "commandrun"]
timestamp: 2026-10-02T07:28:55.582038+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The command located the scan-time feedback handling in app.py and the corresponding feedback APIs in tags.py. _refresh_scan_feedback is designed to honor persisted human feedback without resurrecting deleted axes or promoting machine-derived axes into user tags.

## Facts
- imgtagplus/app.py defines _refresh_scan_feedback at line 46.
- imgtagplus/app.py defines _tag_with at line 136.
- _refresh_scan_feedback reads the image XMP sidecar and purges stale user tags with confirmed_by "unvetted".
- _refresh_scan_feedback applies persisted feedback only to human-asserted axes, re-asserting user_confirmed and user_override records while skipping pure derived axes.
- imgtagplus/tags.py defines merge_tags at line 419, hash_prefix_pattern at line 533, build_feedback_artifact at line 546, and apply_feedback_at_scan at line 602.

## Concepts
- scan feedback
- XMP sidecar
- human feedback
- user tags
- derived tags

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
