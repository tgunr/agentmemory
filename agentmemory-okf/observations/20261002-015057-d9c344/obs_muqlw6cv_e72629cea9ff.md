---
type: FileRead
title: Read imgtagplus/tagger.py - CLIP ONNX image tagger
description: Core tagging module for imgtagplus-fork project
resource: agentmemory://observation/obs_muqlw6cv_e72629cea9ff
tags: ["CLIP image tagging", "ONNX Runtime", "zero-shot classification", "BPE tokenizer", "imgtagplus", "fileread"]
timestamp: 2026-10-02T06:52:53.932141+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read the tagger.py module which is the core CLIP-based image tagging component. It loads ONNX-exported CLIP models, includes a custom lightweight BPE tokenizer, and performs zero-shot image classification. Understanding this file is essential for working with the image tagging pipeline.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Implements CLIP-based image tagger using ONNX Runtime
- Downloads CLIP ViT-B/32 ONNX model from Xenova/clip-vit-base-patch32 on first use
- Performs zero-shot classification against tag vocabulary from imgtagplus.tags
- Includes _SimpleTokenizer class - minimal BPE tokenizer avoiding transformers dependency
- Uses ImageNet normalization, 224x224 image size, context length 77
- References onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json files

## Concepts
- CLIP image tagging
- ONNX Runtime
- zero-shot classification
- BPE tokenizer
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
