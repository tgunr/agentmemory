---
type: FileRead
title: Read app.py lines 45-129: scan feedback and tagger dispatch
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py (373 total lines)
resource: agentmemory://observation/obs_muqit7ou_d0d88985eb84
tags: ["scan feedback artifact", "XMP tag sidecar", "derived tags vs user tags", "tagger dispatch", "taxonomy axis validation", "fileread"]
timestamp: 2026-10-02T05:26:36.843595+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

Read the middle section of app.py showing how scan-time feedback is applied to derived tags without clobbering confirmed human input, and how the active tagger is invoked differently depending on whether it supports precomputed embeddings. This is core scan logic where persisted feedback artifacts override fresh analyzer guesses but lose to direct human overrides.

## Facts
- Function _refresh_scan_feedback(image_path) honors persisted human feedback at scan time via read_tag_sidecar
- It reads feedback_for_future_scans and derived_tags from the XMP sidecar, resolves them with apply_feedback_at_scan
- Resolved axes are merged into user_tags with confirmed_by: "unvetted", validated via validate_axis_key (TaxonomyError skips)
- Sidecar is rewritten via write_tag_sidecar preserving file_hash; failures never abort a scan
- Function _tag_with(tagger, image_path, args) dispatches tagger.tag_image; CLIP gets tags/threshold/max_tags, Florence-2 VLMs get only max_tags
- precompute_tag_embeddings attribute determines whether tags and threshold are passed to the tagger
- Read truncated at line 129; hint suggests offset=130 to continue

## Concepts
- scan feedback artifact
- XMP tag sidecar
- derived tags vs user tags
- tagger dispatch
- taxonomy axis validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
