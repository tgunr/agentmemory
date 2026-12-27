---
type: CommandRun
title: Extracted app.py run pipeline lines 121-320
description: sed output from imgtagplus-fork imgtagplus/app.py
resource: agentmemory://observation/obs_mupz1l80_8938fb4ef66d
tags: ["model resolution", "Hugging Face ID", "FlorenceTagger", "CLIP tagger", "image scanning", "progress callback", "vector rasterization", "commandrun"]
timestamp: 2026-10-01T20:13:15.302666+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

The terminal command extracted a section of the main application file showing the run pipeline: model resolution and loading, image discovery, resource monitoring, and the per-image tagging loop. It reveals a dual-model architecture supporting CLIP taggers and Florence VLM models, with vector image rasterization support. No code was modified; this was a read-only inspection of runtime behavior.

## Facts
- Command printed lines 121-320 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
- Model resolution checks AVAILABLE_MODELS dict, falls back to matching raw Hugging Face ID, then defaults to "clip"
- Supports "tagger" type via imgtagplus.tagger.Tagger with precompute_tag_embeddings(TAGS)
- Supports "vlm" type via imgtagplus.vlm.FlorenceTagger with resolved Hugging Face model ID
- Resource Monitor is started before AI model loading
- Image discovery uses scan(args.input, recursive=args.recursive); handles FileNotFoundError and ValueError
- Processing loop uses progress_callback(idx, len(images), str(img_path)) and logs each tagged image
- Vector files in VECTOR_EXTENSIONS are validated and rasterized into isolated temporary PNG before tagging

## Concepts
- model resolution
- Hugging Face ID
- FlorenceTagger
- CLIP tagger
- image scanning
- progress callback
- vector rasterization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
