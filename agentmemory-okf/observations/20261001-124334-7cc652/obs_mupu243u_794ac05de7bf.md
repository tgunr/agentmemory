---
type: FileRead
title: Read imgtagplus/tagger.py CLIP ONNX image tagger
description: Post-tool call observation after reading tagger.py
resource: agentmemory://observation/obs_mupu243u_794ac05de7bf
tags: ["CLIP ViT-B/32", "ONNX Runtime", "zero-shot image classification", "BPE tokenizer", "Hugging Face model caching", "fileread"]
timestamp: 2026-10-01T17:53:41.697606+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read tagger.py, which implements a CLIP ViT-B/32 image tagger backed by ONNX Runtime. The module downloads the model from Hugging Face, caches it locally, and performs zero-shot classification against tags from imgtagplus.tags using a custom lightweight BPE tokenizer instead of the transformers library.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Implements a CLIP-based image tagger using ONNX Runtime for zero-shot classification
- Downloads and caches CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32
- Uses vision_model.onnx, text_model.onnx, and tokenizer.json from the model repo
- Includes a minimal _SimpleTokenizer BPE tokenizer to avoid heavy transformers dependency
- CLIP preprocessing constants: ImageNet-normalised mean/std, 224px image size, context length 77
- Defines special token IDs: SOT 49406, EOT 49407, tag embedding batch size 64
- Depends on numpy and PIL (Pillow)

## Concepts
- CLIP ViT-B/32
- ONNX Runtime
- zero-shot image classification
- BPE tokenizer
- Hugging Face model caching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
