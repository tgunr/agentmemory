---
type: FileRead
title: Read tagger.py CLIP image tagger implementation
description: imgtagplus/tagger.py — CLIP ViT-B/32 ONNX-based zero-shot tagger
resource: agentmemory://observation/obs_mupvfvuh_40760c0ed153
tags: ["CLIP zero-shot classification", "ONNX Runtime", "BPE tokenizer", "image tagging", "embedding cache", "fileread"]
timestamp: 2026-10-01T18:32:23.798330+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the CLIP-based image tagger module implementing zero-shot classification against the imgtagplus tag vocabulary. It downloads and caches ONNX-exported CLIP ViT-B/32 from Hugging Face, includes a self-contained BPE tokenizer, and defines image preprocessing and tokenizer constants. The read was truncated before the full implementation.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Uses ONNX Runtime with CLIP ViT-B/32 model from Hugging Face repo Xenova/clip-vit-base-patch32
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json; cached locally on first use
- Image preprocessing uses ImageNet normalization with mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], image size 224
- Tokenizer constants: SOT=49406, EOT=49407, context length 77, tag embedding batch size 64, logit scale 100.0
- Implements minimal BPE tokenizer (_SimpleTokenizer) reading HF tokenizer.json without transformers dependency
- Tokenizer vocab from data["model"]["vocab"], merges from data["model"]["merges"]
- encode() lowercases text, wraps tokens with SOT/EOT; tokenize() pads to context length 77 as int64 array
- Tag embeddings cached with prefix "clip_tag_embeddings"
- Content truncated at ~line 99 during read (limit 120 lines)

## Concepts
- CLIP zero-shot classification
- ONNX Runtime
- BPE tokenizer
- image tagging
- embedding cache

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
