---
type: FileRead
title: Read CLIP image tagger source code
description: imgtagplus/tagger.py - ONNX Runtime CLIP tagger
resource: agentmemory://observation/obs_mupv176v_b31a4eb15a6b
tags: ["CLIP ViT-B/32 ONNX Runtime", "zero-shot image tagging", "BPE tokenizer", "imgtagplus", "fileread"]
timestamp: 2026-10-01T18:20:58.659749+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the source of tagger.py, which implements a CLIP ViT-B/32 zero-shot image tagger backed by ONNX Runtime. The file contains a lightweight BPE tokenizer, model download/caching logic from Hugging Face, and constants for CLIP preprocessing. Understanding this file is key to how image tagging embeddings are computed in imgtagplus.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Implements a CLIP-based zero-shot image tagger using ONNX Runtime
- Downloads and caches CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Uses vision_model.onnx and text_model.onnx with tokenizer.json
- Includes a minimal _SimpleTokenizer BPE tokenizer to avoid heavy transformers dependency
- CLIP preprocessing: ImageNet normalisation, image size 224, context length 77, logit scale 100.0
- Token special IDs: SOT 49406, EOT 49407
- Tag embeddings are cached with prefix clip_tag_embeddings and batched at size 64

## Concepts
- CLIP ViT-B/32 ONNX Runtime
- zero-shot image tagging
- BPE tokenizer
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
