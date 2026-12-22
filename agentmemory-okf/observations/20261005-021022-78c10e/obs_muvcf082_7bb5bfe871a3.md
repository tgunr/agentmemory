---
type: FileRead
title: Read tagger.py lines 315-340: embedding cache path and image loading
description: post_tool_call hook for read_file on imgtagplus/tagger.py
resource: agentmemory://observation/obs_muvcf082_7bb5bfe871a3
tags: ["image preprocessing", "CLIP model input pipeline", "tag embedding cache", "centre crop", "NCHW tensor format", "fileread"]
timestamp: 2026-10-05T14:26:27.166311+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

The agent read lines 315-340 of tagger.py, revealing the tag embedding cache keying strategy and the CLIP image preprocessing pipeline. The cache path derives from an ordered tag vocabulary hash, ensuring deterministic cache lookups. The image loader performs centre cropping, normalization, and HWC-to-NCHW conversion to produce model-ready tensors.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py
- Total lines: 340, file size: 13112 bytes, not truncated
- Method _tag_embedding_cache_path (lines 315-318) generates a cache filename using SHA-256 hex digest of newline-joined tags, truncated to 16 characters, prefixed with _TAG_EMBED_CACHE_PREFIX and .npy extension
- Static method _load_image (lines 320-339) loads an image as RGB, centre-crops to _IMAGE_SIZE using bicubic resize, normalises with _MEAN and _STD, and transposes from HWC to NCHW with a batch dimension
- Image pipeline outputs a float32 numpy array ready for CLIP model input

## Concepts
- image preprocessing
- CLIP model input pipeline
- tag embedding cache
- centre crop
- NCHW tensor format

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
