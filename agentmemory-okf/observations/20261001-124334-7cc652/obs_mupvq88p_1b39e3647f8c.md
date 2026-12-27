---
type: FileRead
title: Read tagger.py showing Tagger CLIP class
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py, offset 121 limit 120
resource: agentmemory://observation/obs_mupvq88p_1b39e3647f8c
tags: ["ONNX Runtime", "CLIP zero-shot image tagging", "Tokenizer character fallback", "Execution providers CPU CUDA MPS CoreML", "Text embedding caching", "fileread"]
timestamp: 2026-10-01T18:40:26.421258+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the Tagger implementation which initializes ONNX Runtime inference sessions for CLIP visual and text models, downloads model artifacts from Hugging Face into a local cache, and exposes precompute_tag_embeddings for caching normalized text embeddings with batched processing. The tokenizer includes a character-level fallback for out-of-vocabulary pieces.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Lines 121-131 show _SimpleTokenizer encoding with character-level fallback for unknown tokens
- Tagger class is a zero-shot image tagger backed by CLIP ONNX models
- __init__ defaults model cache dir to ~/.cache/imgtagplus and downloads visual, text, and tokenizer files from Hugging Face
- ONNX Runtime session providers support CPU, CUDA, and MPS (CoreML) with CPU fallback
- precompute_tag_embeddings prefixes each tag with "a photo of " and caches normalized text embeddings as .npy files
- Text embeddings are processed in batches sized by _TAG_EMBED_BATCH_SIZE

## Concepts
- ONNX Runtime
- CLIP zero-shot image tagging
- Tokenizer character fallback
- Execution providers CPU CUDA MPS CoreML
- Text embedding caching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
