---
type: CommandRun
title: Inspected imgtagplus metadata and tags module APIs
description: Ran grep and Python introspection in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq2a5o8_5f996e78b33e
tags: ["Python module introspection", "sidecar tag handling", "apply_feedback_at_scan", "imgtagplus", "commandrun"]
timestamp: 2026-10-01T21:43:53.909961+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Explored the imgtagplus fork's metadata and tags modules to understand the public API surface and sidecar/tag handling functions. The tags.py module contains the feedback application logic (apply_feedback_at_scan) that governs how user feedback modifies derived tags during scanning, which is central to the tag merging behavior.

## Facts
- imgtagplus/metadata.py defines write_xmp, sidecar_path_for_image, read_xmp_tags, _build_xmp, _read_existing_tags, tag_sidecar_path_for_image, compute_file_hash, read_tag_sidecar, write_tag_sidecar
- metadata.py module-level constants include _NS and _OWNED_SIDECAR_KEYS; no Lock/lock references found in first 30 grep results
- imgtagplus/tags.py public API includes apply_feedback_at_scan, build_feedback_artifact, make_derived_tag, make_override, make_user_tag, merge_tags, validate_axis_key, validate_confidence, label_for
- apply_feedback_at_scan applies persisted feedback at scan time: deletions suppress derived tags, overrides replace them, user-confirmed axes win; derived_tags are never mutated in place

## Concepts
- Python module introspection
- sidecar tag handling
- apply_feedback_at_scan
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
