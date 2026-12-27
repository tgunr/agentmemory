---
type: FileRead
title: Read tagger.py (CLIP-based image tagger)
description: Core module: ONNX CLIP ViT-B/32 zero-shot image tagging
resource: agentmemory://observation/obs_mupzbrwe_2eca0356938e
tags: ["CLIP zero-shot classification", "ONNX Runtime", "BPE tokenizer", "image tagging", "fileread"]
timestamp: 2026-10-01T20:21:10.522728+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the tagger module implementing zero-shot image tagging with a CLIP ViT-B/32 ONNX model. It includes a lightweight BPE tokenizer, preprocessing constants, and model/cache configuration; output was truncated mid-tokenizer internals.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Uses CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- CLIP image preprocessing: ImageNet normalization with mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], image size 224
- Tokenizer special tokens: SOT 49406, EOT 49407, context length 77
- Tag embedding batch size 64; cache prefix clip_tag_embeddings; logit scale 100.0
- Minimal BPE tokenizer (_SimpleTokenizer) reads HF tokenizer.json, builds vocab and merges
- encode() lowercases/strips text, surrounds tokens with SOT/EOT; tokenize() pads to 77-length int64 array

## Concepts
- CLIP zero-shot classification
- ONNX Runtime
- BPE tokenizer
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
