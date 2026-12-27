---
type: FileRead
title: Read imgtagplus/tagger.py CLIP ONNX image tagger
description: Tool: read_file, path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_muqnc9l8_ad87cbe3d97b
tags: ["CLIP zero-shot image tagging", "ONNX Runtime inference", "BPE tokenizer", "imgtagplus", "fileread"]
timestamp: 2026-10-02T07:33:24.234188+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read the tagger.py module which provides CLIP ViT-B/32 based zero-shot image tagging via ONNX Runtime. It caches model files locally after first download from Hugging Face and includes a lightweight custom BPE tokenizer to keep dependencies minimal. This is the core inference engine for the imgtagplus tagging system.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Implements a CLIP-based zero-shot image tagger using ONNX Runtime
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Includes a minimal BPE tokenizer (_SimpleTokenizer) to avoid heavy transformers dependency
- Tokenizer constants: SOT=49406, EOT=49407, context length=77
- Image preprocessing: ImageNet normalization with mean/std arrays, image size 224
- Logit scale constant set to 100.0; tag embedding batch size 64

## Concepts
- CLIP zero-shot image tagging
- ONNX Runtime inference
- BPE tokenizer
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
