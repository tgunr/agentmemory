---
type: Search
title: Search for "user_deleted_axes" in /tmp/tags_view.py
description: 149 matches found, output truncated
resource: agentmemory://observation/obs_muqm53qk_d2d613ae16c6
tags: ["sidecar merge", "feedback artifact", "user deletions", "tag axes", "search"]
timestamp: 2026-10-02T06:59:50.443070+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The search located 149 occurrences of "user_deleted_axes" in /tmp/tags_view.py. Visible matches include the merge_sidecar adapter that forwards user_deletions to merge_tags, and build_feedback_artifact which documents user_deleted_axes as deleted axes in the feedback_for_future_scans artifact. Output was truncated; full listing requires offset.

## Facts
- File searched: /tmp/tags_view.py
- Pattern: "user_deleted_axes"
- Total matches: 149 (lower bound, truncated)
- merge_sidecar() unpacks sidecar keys including user_deletions into merge_tags() and wraps result in {"axes": ...}
- build_feedback_artifact() records user_deleted_axes as axes the human deleted, along with user_confirmed_axes and user_overrides
- Artifact omits axes with no human input and returns {} when there is no human input

## Concepts
- sidecar merge
- feedback artifact
- user deletions
- tag axes

## Files
- `/tmp/tags_view.py`

_Importance: 4 · Confidence: 1_
