---
type: FileRead
title: Read imgtagplus app.py model loading and image tagging loop
description: Lines 141-230 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_mupwg8cg_5d15d54defa2
tags: ["AI model loading (CLIP tagger vs Florence-2 VLM)", "image tagging pipeline", "XMP metadata writing", "error handling with user prompt", "progreso de procesamiento de imágenes", "fileread"]
timestamp: 2026-10-01T19:00:39.610282+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read lines 141-230 of app.py revealing the core application flow: starting a resource monitor, loading either a CLIP tagger or Florence-2 VLM based on model_info["type"], then iterating through images to tag them and write XMP metadata. The code branches tag_image() arguments depending on tagger capabilities and handles per-image errors with an interactive continuation prompt.

## Facts
- Resource monitor is started before model loading and stopped on model load failure
- Two model types are supported: "tagger" (CLIP-based Tagger with precompute_tag_embeddings) and VLM (FlorenceTagger using resolved Hugging Face ID from model_info["id"])
- Image processing loop iterates over images with progress_callback support and per-image error handling
- CLIP taggers call tag_image with tags, threshold, and max_tags; Florence-2 VLMs ignore threshold/tags and only receive max_tags
- Tag results are written to XMP sidecar files via write_xmp() with overwrite controlled by args.overwrite
- Processing errors increment error_count, log the error, and prompt the user via _prompt_on_error() to decide whether to continue
- Output was truncated at line 230 mid-error-handling block

## Concepts
- AI model loading (CLIP tagger vs Florence-2 VLM)
- image tagging pipeline
- XMP metadata writing
- error handling with user prompt
- progreso de procesamiento de imágenes

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
