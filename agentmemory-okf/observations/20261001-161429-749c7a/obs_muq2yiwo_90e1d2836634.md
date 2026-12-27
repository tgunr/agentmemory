---
type: discovery
title: Tag merge and feedback artifact implementation found
description: Explored imgtagplus/tags.py and server.py locking usage
resource: agentmemory://observation/obs_muq2yiwo_90e1d2836634
tags: ["tag merging precedence", "feedback artifact", "image lock", "fusion de etiquetas", "discovery"]
timestamp: 2026-10-01T22:02:50.805094+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Searched server.py and tags.py to locate tag state locking and tag merging logic. Found _get_image_lock used in server.py around image_path operations, and discovered merge_tags with explicit axis precedence plus build_feedback_artifact which captures only confirmed/deleted/overridden axes from human input.

## Facts
- server.py lines 342-363 import _get_image_lock from imgtagplus.metadata and use it as a context manager around image_path in two locations
- tags.py defines normalize_key (line 195), validate_axis_key (line 268), make_user_tag (line 326), make_override (line 354), merge_tags (line 379), build_feedback_artifact (line 487), taxonomy_summary (line 601)
- merge_tags precedence per axis (highest wins): user_tags confirmed_by="user" > user_overrides > user_tags confirmed_by="unvetted"/taxonomy_owner
- build_feedback_artifact records only human actions: user_confirmed_axes, user_deleted_axes, user_overrides; omits axes with no input; returns {} when no human input

## Concepts
- tag merging precedence
- feedback artifact
- image lock
- fusion de etiquetas

## Files
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
