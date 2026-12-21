---
type: FileRead
title: Read imgtagplus/tagger.py — CLIP ONNX image tagger
description: First 160 lines of the tagger module showing model config and minimal BPE tokenizer
resource: agentmemory://observation/obs_mupyf9pu_98e11d5adeb4
tags: ["CLIP image tagger", "ONNX Runtime", "zero-shot classification", "BPE tokenizer", "ViT-B/32", "fileread"]
timestamp: 2026-10-01T19:55:53.968719+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the first 160 lines of tagger.py, which implements a CLIP-based zero-shot image tagger using ONNX Runtime. The module downloads and caches the ViT-B/32 vision and text models plus tokenizer from Hugging Face, includes ImageNet normalization constants, and ships a minimal BPE tokenizer (_SimpleTokenizer) to avoid the full transformers dependency. This establishes the core inference architecture for the image tagging system.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Image preprocessing: 224x224 with ImageNet mean/std normalization
- CLIP special tokens: SOT=49406, EOT=49407, context length=77
- Tag embedding batch size=64, logit scale=100.0, cache prefix=clip_tag_embeddings
- Implements _SimpleTokenizer to avoid heavy transformers dependency; supports encode() and tokenize()
- Performs zero-shot classification against tag vocabulary from imgtagplus.tags

## Concepts
- CLIP image tagger
- ONNX Runtime
- zero-shot classification
- BPE tokenizer
- ViT-B/32

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
