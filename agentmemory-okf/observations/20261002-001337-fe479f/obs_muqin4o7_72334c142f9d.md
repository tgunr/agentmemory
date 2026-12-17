---
type: FileRead
title: Inspect image tagging and feedback logic
description: Examining server.py and tags.py for tag persistence and feedback application
resource: agentmemory://observation/obs_muqin4o7_72334c142f9d
tags: ["sidecar pattern", "content hashing", "data reconciliation", "feedback artifact", "concurrency locking", "fileread"]
timestamp: 2026-10-02T05:21:52.997404+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The user inspected the core logic for managing image sidecars and tag synchronization. This reveals how the system handles file changes (via hashing) and how human feedback/overrides are reconciled with newly scanned derived tags.

## Facts
- imgtagplus/server.py implements _load_tag_state which handles stale content by checking file hashes and dropping derived tags while preserving user tags.
- imgtagplus/server.py implements _save_tag_state which regenerates a feedback artifact from current human edits before writing the sidecar.
- imgtagplus/tags.py contains apply_feedback_at_scan which merges persisted feedback (confirmed axes, deleted axes, overrides) with freshly derived tags.
- Tag persistence uses a per-image lock via _get_image_lock to ensure atomicity.

## Concepts
- sidecar pattern
- content hashing
- data reconciliation
- feedback artifact
- concurrency locking

## Files
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
