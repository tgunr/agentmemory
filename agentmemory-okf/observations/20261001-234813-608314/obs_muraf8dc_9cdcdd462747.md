---
type: FileRead
title: Read app.py scan feedback and taxonomy persistence code
description: app.py lines 40-114: feedback index building and derived tag persistence
resource: agentmemory://observation/obs_muraf8dc_9cdcdd462747
tags: ["CLIP image tagging", "feedback sidecar JSON", "taxonomy axes", "derived_tags", "scan pipeline", "Python", "fileread"]
timestamp: 2026-10-02T18:19:33.788991+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

Reading app.py revealed the scan pipeline persists CLIP-derived taxonomy tags into per-image JSON sidecars before applying feedback. The code documents a fix for a dead feedback path: derived_tags was never written, so fresh scans stored no usable feedback. Human input takes precedence over analyzer output on shared taxonomy axes.

## Facts
- app.py is 532 lines total and 20,891 bytes; this read covered lines 40-114 with offset 40 and limit 75, and was truncated.
- _scan_roots returns a set of directories a scan reads feedback from: the parent of every image path plus the output_dir when supplied.
- _build_feedback_index globs *TAG_SIDECAR_SUFFIX under each root, deduplicates sidecars, parses JSON, and collects non-empty feedback_for_future_scans dicts into one flat list; collect_similar_feedback buckets them by hash prefix when scoring candidates.
- _persist_scan_taxonomy computes the file hash, reads the tag sidecar, derives taxonomy tags with derive_tags_from_clip_results, and persists derived_tags into the JSON sidecar.
- Previously the scan loop wrote XMP and re-read the sidecar for feedback, but nothing wrote derived_tags, so fresh scans left the sidecar empty and the feedback path was dead.
- Human-confirmed, overridden, or deleted axes are preserved; pure derived records are replaced by a fresh scan, and _refresh_scan_feedback re-asserts them afterwards.
- Imports include apply_feedback_at_scan, collect_similar_feedback, derive_tags_from_clip_results, make_override, validate_axis_key, compute_file_hash, and read_tag_sidecar.

## Concepts
- CLIP image tagging
- feedback sidecar JSON
- taxonomy axes
- derived_tags
- scan pipeline
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
