---
type: FileRead
title: Read app.py model loading and image processing logic
description: Lines 236-320 of imgtagplus/app.py
resource: agentmemory://observation/obs_muqo005v_bc7dc0939e6e
tags: ["Python", "AI model loading", "tagger", "FlorenceTagger", "image processing", "vector rasterization", "fileread"]
timestamp: 2026-10-02T07:51:51.760134+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read a section of app.py showing the main processing flow: model resolution with clip fallback, image discovery, resource monitoring, conditional loading of tagger vs FlorenceTagger models, and the per-image processing loop including vector file handling and progress callbacks.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Unknown model_id falls back to 'clip' model with a warning log
- Image scanning uses scan(args.input, recursive=args.recursive), returning 1 on scan failure, 0 on no images
- Resource monitor (Monitor class) is started before model loading
- Tagger models load via imgtagplus.tagger.Tagger with precompute_tag_embeddings(TAGS); VLM models load via imgtagplus.vlm.FlorenceTagger using resolved Hugging Face ID
- Vector file extensions are detected via VECTOR_EXTENSIONS; --no-vector skips them, otherwise they are rasterized to temp PNG
- Progress callback is invoked per image with (idx, total, path) and failures are logged as warnings

## Concepts
- Python
- AI model loading
- tagger
- FlorenceTagger
- image processing
- vector rasterization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
