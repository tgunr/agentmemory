---
type: FileRead
title: Read app.py processing loop (lines 131-223)
description: Main run() function: model loading and per-image tagging pipeline
resource: agentmemory://observation/obs_mupvfslp_100ee5cb235c
tags: ["model dispatch", "XMP sidecar writing", "progress callback", "CLIP tagger vs Florence VLM", "fileread"]
timestamp: 2026-10-01T18:32:19.594044+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the middle section of app.py covering the main execution pipeline: resource monitor startup, conditional model loading for CLIP tagger vs Florence VLM, and the per-image loop that dispatches tag_image with different arguments, writes XMP sidecars, and tracks success/error counts. Output was truncated near the end.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- If no images found, logs warning, calls progress_callback(0,0,"") if present, returns 0
- Starts a Monitor() resource monitor before model loading
- Model type "tagger" loads imgtagplus.tagger.Tagger with model_dir and accelerator, then precompute_tag_embeddings(TAGS)
- Other type loads imgtagplus.vlm.FlorenceTagger using resolved HF model id (model_info["id"]), model_dir, accelerator
- On model load failure, stops monitor and returns 1
- Per image: progress_callback(idx, len(images), str(img_path)) called if present
- Tagger with precompute_tag_embeddings uses tag_image(img_path, tags=TAGS, threshold=args.threshold, max_tags=args.max_tags)
- Florence VLM uses tag_image(img_path, max_tags=args.max_tags) only
- Writes XMP via write_xmp(img_path, tag_names, output_dir, overwrite); collects xmp dirs; counts successes/errors

## Concepts
- model dispatch
- XMP sidecar writing
- progress callback
- CLIP tagger vs Florence VLM

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
