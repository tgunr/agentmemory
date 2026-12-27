---
type: FileRead
title: Read tagger.py - CLIP ONNX image tagger source
description: First 80 lines of 340 in imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupucgh1_25551e56cb8d
tags: ["CLIP zero-shot classification", "ONNX Runtime inference", "BPE tokenizer", "imgtagplus", "imgtagplus.tagger", "fileread"]
timestamp: 2026-10-01T18:01:44.291832+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of tagger.py, a CLIP-based zero-shot image tagger that uses ONNX Runtime for inference. The file defines a minimal BPE tokenizer (_SimpleTokenizer) to avoid the transformers dependency, loads ONNX vision/text models from Xenova/clip-vit-base-patch32 on Hugging Face, and classifies images against a tag vocabulary from imgtagplus.tags. Content was truncated, so lines 81-340 remain unread.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Total lines: 340, file size: 13112 bytes, truncated at line 80
- Module is a CLIP-based zero-shot image tagger using ONNX Runtime
- Downloads and caches CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32
- Vision model file: onnx/vision_model.onnx; text model: onnx/text_model.onnx; tokenizer: tokenizer.json
- CLIP preprocessing constants: mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], image size 224
- Custom _SimpleTokenizer class implements BPE tokenization without heavy transformers dependency
- Special tokens: SOT 49406, EOT 49407, context length 77, tag embed batch size 64, logit scale 100.0
- Imports include numpy, PIL Image, pathlib, hashlib, json, logging, os

## Concepts
- CLIP zero-shot classification
- ONNX Runtime inference
- BPE tokenizer
- imgtagplus
- imgtagplus.tagger

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
