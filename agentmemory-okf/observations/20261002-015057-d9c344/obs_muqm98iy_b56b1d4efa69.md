---
type: Search
title: Search app.py for tagger and metadata write functions
description: Content search in app.py for _tag_with, results assignments, and write_xmp( with 20 lines context
resource: agentmemory://observation/obs_muqm98iy_b56b1d4efa69
tags: ["Python", "image tagging", "tagger abstraction", "XMP metadata", "sidecar feedback", "CLIP", "Florence-2", "search"]
timestamp: 2026-10-02T07:03:03.272387+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 2
confidence: 1
---
# Summary

A content search of the ImgTagPlus app.py inspected how per-image tagging delegates to different taggers and how feedback is persisted to a sidecar. The result was truncated at 108 matches, so only nearby definitions and call sites were visible. This helps locate tagging logic and metadata/feedback write paths for further editing.

## Facts
- Search path was /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py with pattern def _tag_with|results = |write_xmp\( and output_mode content.
- Search reported total_count 108 and was truncated; total_count_is_lower_bound is true, so more matches exist beyond the visible output.
- Function _tag_with(tagger, image_path: Path, args: argparse.Namespace) is defined at line 136 and returns a list of tuple-str/float pairs.
- _tag_with calls tagger.tag_image with tags=TAGS, threshold=args.threshold, and max_tags=args.max_tags when tagger has precompute_tag_embeddings; otherwise it calls tag_image with only max_tags=args.max_tags.
- The docstring says CLIP needs tags/threshold while Florence-2 VLMs ignore those arguments.
- Near line 126, write_tag_sidecar is called with image_path, user_tags, user_overrides, and file_hash after a taxonomy/feedback update sets changed True; exceptions are logged as a warning and do not break a scan.

## Concepts
- Python
- image tagging
- tagger abstraction
- XMP metadata
- sidecar feedback
- CLIP
- Florence-2

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
