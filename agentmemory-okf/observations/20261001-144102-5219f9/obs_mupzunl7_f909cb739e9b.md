---
type: FileRead
title: Read imgtagplus/tagger.py CLIP image tagger source
description: cat -n of tagger.py in imgtagplus-fork project
resource: agentmemory://observation/obs_mupzunl7_f909cb739e9b
tags: ["ONNX Runtime", "CLIP ViT-B/32", "zero-shot image classification", "BPE tokenizer", "Hugging Face model caching", "fileread"]
timestamp: 2026-10-01T20:35:51.398601+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the contents of imgtagplus/tagger.py to understand the image tagging implementation. The file implements a CLIP ViT-B/32 zero-shot tagger with ONNX Runtime, a custom lightweight BPE tokenizer, and local model caching from Hugging Face.

## Facts
- imgtagplus/tagger.py is a CLIP-based image tagger using ONNX Runtime
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use, caches locally
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Performs zero-shot classification against tag vocabulary defined in imgtagplus.tags
- Uses ImageNet normalization, image size 224, logit scale 100.0, context length 77
- Includes minimal BPE _SimpleTokenizer to avoid heavy transformers dependency; SOT=49406, EOT=49407
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py

## Concepts
- ONNX Runtime
- CLIP ViT-B/32
- zero-shot image classification
- BPE tokenizer
- Hugging Face model caching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
