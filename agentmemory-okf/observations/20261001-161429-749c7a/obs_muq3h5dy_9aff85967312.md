---
type: CommandRun
title: Inspected imgtagplus sidecar write and feedback API
description: Post-tool inspection of the metadata and tags modules in imgtagplus-fork
resource: agentmemory://observation/obs_muq3h5dy_9aff85967312
tags: ["taxonomy sidecar JSON", "read-modify-write atomic write", "scan-time feedback application", "tag overrides and deletions", "Python inspect.signature", "commandrun"]
timestamp: 2026-10-01T22:17:19.745830+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 6
confidence: 1
---
# Summary

The agent inspected the imgtagplus library to understand how taxonomy sidecars are written and how persisted feedback is applied during scans. The findings clarify an atomic merge-write contract and a scan-time reconciliation rule for deletions, overrides, and user confirmations.

## Facts
- write_tag_sidecar signature: image_path plus keyword args derived_tags, user_tags, user_deletions, user_overrides, feedback, output_dir, file_hash, and merge (default True), returning a Path.
- read_tag_sidecar takes image_path and optional output_dir, returning a dict.
- write_tag_sidecar with merge=True performs a read-modify-write that preserves unknown keys and updates only taxonomy-owned keys, writing atomically via a temp file and os.replace.
- apply_feedback_at_scan(feedback, derived_tags) returns a dict of tag dicts and applies persisted feedback at scan time: deletions suppress re-emitted derived tags, overrides replace them, and user-confirmed axes win outright.
- apply_feedback_at_scan reads user_confirmed_axes, user_deleted_axes, and user_overrides, validates axis and value keys via validate_axis_key and validate_value_key, skips invalid entries on TaxonomyError, and marks confirmed tags with confirmed_by set to user.
- The inspection ran from /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python and confirmed derived_tags are never mutated in place.

## Concepts
- taxonomy sidecar JSON
- read-modify-write atomic write
- scan-time feedback application
- tag overrides and deletions
- Python inspect.signature

_Importance: 6 · Confidence: 1_
