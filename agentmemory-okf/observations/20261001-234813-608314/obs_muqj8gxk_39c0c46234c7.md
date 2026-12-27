---
type: FileRead
title: Read app.py lines 50-109: feedback merge and tagger dispatch
description: Inspecting imgtagplus/app.py to understand scan-time feedback handling and per-tagger invocation
resource: agentmemory://observation/obs_muqj8gxk_39c0c46234c7
tags: ["tag sidecar", "XMP sidecar", "derived tags", "feedback resolution", "unvetted user tags", "apply_feedback_at_scan", "validate_axis_key", "tagger abstraction", "fileread"]
timestamp: 2026-10-02T05:38:28.662548+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 2
confidence: 1
---
# Summary

The read covered a helper that folds saved feedback into derived tags as unvetted user tags, then a dispatcher that adapts tag_image arguments per tagger type. This documents how user feedback is merged and how CLIP and Florence-2 are invoked differently.

## Facts
- The code reads the tag sidecar via read_tag_sidecar(image_path) and returns early when feedback_for_future_scans or derived_tags is missing.
- It calls apply_feedback_at_scan(feedback, derived) and writes resolved axes into user_tags with confirmed_by set to unvetted, overriding prior entries per axis.
- Axis keys are validated with validate_axis_key; TaxonomyError causes that axis to be skipped.
- Persistence uses write_tag_sidecar with the sidecar file_hash or compute_file_hash(image_path); exceptions are logged and never abort a scan, since the XMP sidecar is the primary artifact.
- _tag_with dispatches to tagger.tag_image: if tagger has precompute_tag_embeddings it passes tags=TAGS, threshold=args.threshold, max_tags=args.max_tags; otherwise only max_tags.
- CLIP takes tags and threshold, while Florence-2 VLMs ignore them.
- File has 373 lines total and 13771 bytes; this view covers lines 50-109 and is truncated.

## Concepts
- tag sidecar
- XMP sidecar
- derived tags
- feedback resolution
- unvetted user tags
- apply_feedback_at_scan
- validate_axis_key
- tagger abstraction
- CLIP threshold
- Florence-2 VLM

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
