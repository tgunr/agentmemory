---
type: FileRead
title: Read tagger.py CLIP model initialization and embedding precomputation
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py lines 141-221
resource: agentmemory://observation/obs_mupu8zji_f6e527c23696
tags: ["ONNX Runtime", "CLIP model", "Hugging Face model download", "text embedding caching", "imgtagplus", "fileread"]
timestamp: 2026-10-01T17:59:02.376991+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read a section of tagger.py showing the CLIP tagger class constructor and its precompute_tag_embeddings method. The constructor downloads and caches ONNX model files from Hugging Face, configures execution providers based on accelerator choice, and initializes visual/text sessions and a tokenizer. The embedding method batch-processes tags with a CLIP-friendly prompt prefix, optionally supplies attention masks, and caches resulting normalized embeddings to avoid recomputation.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- __init__ defers onnxruntime import for clear error messages
- Default model cache directory is ~/.cache/imgtagplus
- Downloads visual, text, and tokenizer model files from Hugging Face, cached after first run
- Supports accelerators: CPU (default), CUDA, and MPS/CoreML with CPU fallback
- Loads CLIP visual and text ONNX InferenceSessions plus a _SimpleTokenizer
- precompute_tag_embeddings caches normalized text embeddings to disk and skips recomputation if cache exists
- Tags are prefixed with "a photo of " before tokenization for better CLIP performance
- Tag embedding computation runs in batches sized by _TAG_EMBED_BATCH_SIZE
- Attention mask is supplied to the text session only if the model expects it

## Concepts
- ONNX Runtime
- CLIP model
- Hugging Face model download
- text embedding caching
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
