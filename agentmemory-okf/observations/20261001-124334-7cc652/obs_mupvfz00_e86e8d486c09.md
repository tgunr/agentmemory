---
type: FileRead
title: Read Tagger implementation section of tagger.py
description: Lines 121-208: tokenizer fallback and Tagger ONNX/CLIP initialization and embedding cache
resource: agentmemory://observation/obs_mupvfz00_e86e8d486c09
tags: ["ONNX Runtime", "CLIP image tagging", "tokenizer fallback", "embedding cache", "fileread"]
timestamp: 2026-10-01T18:32:27.885538+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

The read exposes the core Tagger setup and tokenizer behavior. It initializes ONNX Runtime CLIP visual/text sessions, loads a simple tokenizer, and caches or computes normalized text embeddings for supplied tags.

## Facts
- Tokenizer fallback encodes unknown pieces character-by-character using vocab lookup, defaulting unknown characters to ID 0.
- Tagger accepts model_dir defaulting to ~/.cache/imgtagplus and optional accelerator values cuda or mps.
- ONNX sessions use CPU, CUDA, or CoreML providers based on accelerator and set inter/intra op threads to os.cpu_count() or 1.
- Model files are ensured/downloaded via _ensure_file for visual, text, and tokenizer paths.
- precompute_tag_embeddings loads cached .npy embeddings when available, otherwise processes tags in _TAG_EMBED_BATCH_SIZE batches with "a photo of ..." prompts.

## Concepts
- ONNX Runtime
- CLIP image tagging
- tokenizer fallback
- embedding cache

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
