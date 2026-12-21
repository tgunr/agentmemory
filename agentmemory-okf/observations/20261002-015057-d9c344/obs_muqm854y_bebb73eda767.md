---
type: Search
title: Searched app.py for scan feedback and sidecar logic
description: Search in imgtagplus/app.py for feedback, XMP, scan, and tag sidecar functions
resource: agentmemory://observation/obs_muqm854y_bebb73eda767
tags: ["Python code search", "image metadata sidecar", "XMP metadata", "human feedback overrides", "scan pipeline", "tag taxonomy", "search"]
timestamp: 2026-10-02T07:02:12.224438+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 2
confidence: 1
---
# Summary

A search of `imgtagplus/app.py` surfaced the application scan-feedback logic and its persistence through tag sidecars. The key function re-evaluates stored derived tags while respecting human confirmation, overrides, and deletions before writing metadata safely. The result was truncated, so further matches may exist beyond the displayed lines.

## Facts
- Search pattern was `_tag_with|write_xmp|_refresh_scan_feedback|def scan|write_tag_sidecar` in `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`, with context 8 and content output mode.
- `app.py` imports `compute_file_hash`, `read_tag_sidecar`, `write_tag_sidecar`, and `write_xmp` from `imgtagplus.metadata`; imports `scan` from `imgtagplus.scanner`; and imports `apply_feedback_at_scan`, `make_override`, `validate_axis_key`, `TAGS`, and `TaxonomyError` from `imgtagplus.tags`.
- `_refresh_scan_feedback(image_path: Path)` is defined at line 46 and its docstring says it honors persisted human feedback at scan time, must not resurrect a deleted axis or clobber a confirmed/overridden axis with a fresh analyzer guess, re-evaluates stored `derived_tags` through the feedback artifact, and persists only axes the artifact asserts as human input.
- The snippet shows a `TaxonomyError` handler that continues, an early return when nothing changed, and a `write_tag_sidecar` call passing `image_path`, `user_tags`, `user_overrides`, and `file_hash` from the sidecar or `compute_file_hash(image_path)`.
- The sidecar write is wrapped in a broad exception handler that logs `Could not persist feedback for %s: %s` and never breaks a scan, with `# pragma: no cover`.
- The search reported `total_count` 111 but output was truncated, with a lower-bound note and a hint to use `offset=50` or narrow the pattern/path for more results.

## Concepts
- Python code search
- image metadata sidecar
- XMP metadata
- human feedback overrides
- scan pipeline
- tag taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
