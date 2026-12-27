---
type: CommandRun
title: Verify imgtagplus module API surface and server import
description: Checked metadata/tags function signatures and server importability
resource: agentmemory://observation/obs_muq33sjd_7de26daa46cf
tags: ["imgtagplus API surface", "concurrency locking", "metadata sidecar", "commandrun"]
timestamp: 2026-10-01T22:06:56.563199+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Inspected the imgtagplus package's public API to confirm available helpers before implementation. Notably, metadata lacks a _get_image_lock helper, so any concurrency locking must be handled elsewhere. All expected metadata and tags functions are present with the documented signatures, and the server module imports cleanly.

## Facts
- metadata module does NOT expose _get_image_lock (hasattr False)
- metadata functions present: read_tag_sidecar, write_tag_sidecar, compute_file_hash, sidecar_path_for_image
- write_tag_sidecar signature includes derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, merge params
- tags functions present: merge_tags, build_feedback_artifact, make_user_tag, make_override, validate_axis_key, taxonomy_summary, normalize_key
- server module imports successfully (no error)

## Concepts
- imgtagplus API surface
- concurrency locking
- metadata sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
