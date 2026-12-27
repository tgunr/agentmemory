---
type: FileRead
title: Viewed main processing loop in imgtagplus/app.py lines 120-275
description: imgtagplus-fork project, terminal sed command
resource: agentmemory://observation/obs_mupw6cyj_629dc5bdef1d
tags: ["image tagging pipeline", "CLIP tagger", "Florence-2 VLM", "XMP metadata writing", "progreso_callback", "fileread"]
timestamp: 2026-10-01T18:52:59.029790+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the core processing section of imgtagplus/app.py, revealing how the application scans input images, starts a resource monitor, loads either a CLIP-based tagger or Florence-2 VLM conditionally, iterates over images with progress callbacks, dispatches tagging based on tagger capabilities, and writes XMP sidecar files while tracking successes and errors.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- File read: imgtagplus/app.py, lines 120-275 via sed
- Code discovers images using scan(args.input, recursive=args.recursive) with FileNotFoundError/ValueError handling
- Resource monitor (Monitor class) is started before model loading
- Model loading branches on model_info["type"]: tagger loads imgtagplus.tagger.Tagger and calls precompute_tag_embeddings(TAGS); vlm loads imgtagplus.vlm.FlorenceTagger with model_info["id"] as Hugging Face ID
- Image processing loop calls progress_callback(idx, len(images), str(img_path)) for each image
- Tag dispatch checks getattr(tagger, "precompute_tag_embeddings", None): CLIP-style taggers receive tags/threshold/max_tags; Florence VLMs receive only max_tags
- Results are written via write_xmp(img_path, tag_names, output_dir=args.output_dir, overwrite=getattr(args, "overwrite", False))
- Tracking variables: xmp_dirs set, success_count, error_count

## Concepts
- image tagging pipeline
- CLIP tagger
- Florence-2 VLM
- XMP metadata writing
- progreso_callback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
