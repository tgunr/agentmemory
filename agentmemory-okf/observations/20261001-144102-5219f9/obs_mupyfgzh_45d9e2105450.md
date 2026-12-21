---
type: FileRead
title: CLIP model loading and tag embedding precomputation in tagger.py
description: Lines 160-236 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupyfgzh_45d9e2105450
tags: ["ONNX Runtime InferenceSession", "CLIP text and visual model loading", "tag embedding precomputation and caching", "L2 normalization of embeddings", "fileread"]
timestamp: 2026-10-01T19:56:03.378870+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

The observation shows the model initialization and tag embedding precomputation logic in imgtagplus/tagger.py. It loads ONNX visual and text CLIP sessions with accelerator-aware providers, then computes, normalizes, and caches batched text embeddings for a tag list, reusing cached embeddings when available.

## Facts
- Visual and text CLIP models are loaded via ONNX Runtime InferenceSession from files ensured by _ensure_file
- SessionOptions sets inter_op and intra_op threads to os.cpu_count() or 1
- Execution providers chosen by accelerator: CPU only; CUDAExecutionProvider + CPU for cuda; CoreMLExecutionProvider + CPU for mps
- Tokenizer is loaded as _SimpleTokenizer from the tokenizer file
- precompute_tag_embeddings caches normalized text embeddings to a .npy file and reuses it if present
- Tags are prefixed with "a photo of " before tokenization for better CLIP performance
- Text embeddings are computed in batches of _TAG_EMBED_BATCH_SIZE
- If model output is 3D, the EOT token embedding is extracted using attention_mask sum minus 1
- Embeddings are L2-normalized with norms floored at 1e-8 before caching

## Concepts
- ONNX Runtime InferenceSession
- CLIP text and visual model loading
- tag embedding precomputation and caching
- L2 normalization of embeddings

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
