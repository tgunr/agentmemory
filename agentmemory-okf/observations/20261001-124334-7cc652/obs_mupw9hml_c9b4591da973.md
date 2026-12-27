---
type: FileRead
title: Read tagger.py showing tag_image core logic
description: Lines 236-321 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupw9hml_c9b4591da973
tags: ["ONNX runtime inference", "CLIP image-text embeddings", "cosine similarity", "image tagging", "softmax ranking", "Hugging Face Hub model download", "fileread"]
timestamp: 2026-10-01T18:55:25.047040+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

The read_file tool retrieved lines 236-321 from tagger.py, exposing the core image tagging pipeline. The tag_image method encodes an image through an ONNX vision encoder, computes cosine similarity against precomputed text embeddings, applies softmax ranking with threshold filtering, and returns the top matching tags. Supporting methods handle Hugging Face Hub model downloads, text embedding caching via hashed vocabulary keys, and image loading.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Read offset: 236, limit: 110 lines
- tag_image method (lines 240-299) loads an image via ONNX session, computes embeddings, L2-normalises, and calculates cosine similarity against cached text embeddings
- Uses logit scale of 100 to convert similarities to logits, then softmax for ranking with sigmoid-style thresholding
- Results are filtered by threshold (default 0.25) and capped at max_tags (default 20), returning (tag, score) tuples
- Internal helpers: _ensure_file downloads CLIP assets from Hugging Face Hub, _tag_embedding_cache_path caches text embeddings as .npy keyed by SHA-256 of tag vocabulary, _load_image loads image files
- CLS token extraction applied when image embedding is 3-dimensional

## Concepts
- ONNX runtime inference
- CLIP image-text embeddings
- cosine similarity
- image tagging
- softmax ranking
- Hugging Face Hub model download

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
