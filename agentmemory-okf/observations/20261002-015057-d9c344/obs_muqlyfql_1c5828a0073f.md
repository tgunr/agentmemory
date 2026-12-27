---
type: FileRead
title: Read imgtagplus/tagger.py - CLIP ONNX image tagger
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_muqlyfql_1c5828a0073f
tags: ["CLIP zero-shot image tagging", "ONNX Runtime inference", "BPE tokenization", "imgtagplus", "fileread"]
timestamp: 2026-10-02T06:54:39.401468+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

Read the tagger.py source file which implements a CLIP-based zero-shot image tagger using ONNX Runtime. The file includes a minimal BPE tokenizer, model constants for CLIP ViT-B/32, and configuration for downloading/caching ONNX models from Hugging Face. This reveals the core tagging architecture and dependencies of the imgtagplus-fork project.

## Facts
- CLIP-based image tagger using ONNX Runtime with zero-shot classification
- Downloads and caches CLIP ViT-B/32 ONNX model from Xenova/clip-vit-base-patch32 on first use
- Uses vision_model.onnx, text_model.onnx, and tokenizer.json from HF repo
- ImageNet normalization: mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], image size 224
- Implements minimal BPE _SimpleTokenizer to avoid heavy transformers dependency (SOT=49406, EOT=49407, context length 77)
- Constants: _LOGIT_SCALE=100.0, _TAG_EMBED_BATCH_SIZE=64, _TAG_EMBED_CACHE_PREFIX="clip_tag_embeddings"

## Concepts
- CLIP zero-shot image tagging
- ONNX Runtime inference
- BPE tokenization
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
