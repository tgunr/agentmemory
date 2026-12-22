---
type: FileRead
title: Read image tagging loop in app.py (lines 181-272)
description: Batch processing, CLIP/Florence-2 tagging, XMP output, error handling, and run summary
resource: agentmemory://observation/obs_mupus1sh_2f282eb15e69
tags: ["image tagging", "CLIP model", "Florence-2 VLM", "XMP metadata writing", "batch processing error handling", "fileread"]
timestamp: 2026-10-01T18:13:51.757787+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the core batch tagging loop from imgtagplus app.py. It handles progress callbacks, dispatches to CLIP or Florence-2 taggers with appropriate arguments, writes XMP metadata, handles per-image errors with optional user prompts, and prints a run summary before exiting with a status code based on error count.

## Facts
- Progress callback invoked per image and wrapped in try/except with warning on failure
- CLIP taggers detected via getattr(tagger, "precompute_tag_embeddings", None) and called with tags=TAGS, threshold, max_tags
- Florence-2 VLMs ignore tags/threshold params and are called with only img_path and max_tags
- Tag names extracted from results, logged, then written to XMP via write_xmp()
- Processing exceptions increment error_count, log the error, and call _prompt_on_error to decide whether to continue or abort
- monitor.stop() collects stats, runtime formatted, and a summary block printed to stdout (visible even in silent mode)
- Return code is 0 when error_count == 0, otherwise 2
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py, 272 total lines, 10043 bytes

## Concepts
- image tagging
- CLIP model
- Florence-2 VLM
- XMP metadata writing
- batch processing error handling

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
