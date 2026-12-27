---
type: FileRead
title: Read tagger.py - CLIP-based image tagger (ONNX)
description: imgtagplus package; CLIP ViT-B/32 zero-shot classifier
resource: agentmemory://observation/obs_muptpu5s_e0e4352e2c1f
tags: ["CLIP zero-shot classification", "ONNX Runtime", "BPE tokenizer", "image tagging", "fileread"]
timestamp: 2026-10-01T17:44:08.939543+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the tagger module implementing CLIP-based zero-shot image tagging with ONNX Runtime. It includes a lightweight BPE tokenizer, ImageNet preprocessing, and cached tag embeddings. Content was truncated mid-tokenizer implementation.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- CLIP ViT-B/32 served via ONNX Runtime; model downloaded from Hugging Face repo "Xenova/clip-vit-base-patch32" on first use and cached locally
- Zero-shot classification against tag vocabulary defined in imgtagplus.tags
- Image preprocessing: ImageNet normalization (mean [0.48145466,0.4578275,0.40821073], std [0.26862954,0.26130258,0.27577711]), 224x224
- Minimal BPE tokenizer reads HF tokenizer.json, avoiding heavy transformers dependency
- CLIP tokenizer special tokens: SOT=49406, EOT=49407, context length=77
- Tag embedding batch size 64; cache prefix "clip_tag_embeddings"; logit scale 100.0
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json

## Concepts
- CLIP zero-shot classification
- ONNX Runtime
- BPE tokenizer
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
