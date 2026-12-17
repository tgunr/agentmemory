---
type: CommandRun
title: Examine tag state management logic
description: Inspecting imgtagplus/tags.py and imgtagplus/server.py
resource: agentmemory://observation/obs_muqjiu2e_25695ca049c9
tags: ["sidecar metadata", "stale content handling", "file hashing", "concurrency locking", "derived vs user tags", "commandrun"]
timestamp: 2026-10-02T05:46:32.244463+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of tag loading and saving to understand how sidecar metadata is persisted and how stale content is handled when image hashes change. This provides clarity on the data consistency model for user vs. derived tags.

## Facts
- imgtagplus/server.py implements _load_tag_state which handles stale content by dropping derived tags and deletions if the file hash changes.
- imgtagplus/server.py implements _save_tag_state which uses an image-specific lock and regenerates feedback artifacts during the save process.
- Sidecar files track derived_tags, user_tags, user_overrides, and user_deletions.
- A hash prefix pattern mechanism exists for bucketing files via hash prefixes.

## Concepts
- sidecar metadata
- stale content handling
- file hashing
- concurrency locking
- derived vs user tags

## Files
- `imgtagplus/tags.py`
- `imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
