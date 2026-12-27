---
type: FileRead
title: Read CLIP image tagger source code
description: imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupz1lc5_3d726d911c02
tags: ["CLIP", "ONNX Runtime", "zero-shot image classification", "BPE tokenizer", "Python", "fileread"]
timestamp: 2026-10-01T20:13:15.456600+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

Read the contents of tagger.py via cat command. The file implements a CLIP-based zero-shot image tagger using ONNX Runtime, downloading and caching the CLIP ViT-B/32 model from Hugging Face. It contains a custom lightweight BPE tokenizer to avoid the transformers dependency, along with image preprocessing constants and embedding batching logic.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- CLIP-based image tagger using ONNX Runtime for zero-shot classification
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Image preprocessing: 224x224 resize with ImageNet normalization (mean/std constants defined)
- Includes _SimpleTokenizer class — minimal BPE tokenizer reading HF tokenizer.json to avoid heavy transformers dependency
- Tokenizer constants: SOT token 49406, EOT token 49407, context length 77
- Tag embedding batch size 64, cache prefix clip_tag_embeddings, logit scale 100.0
- Tag vocabulary defined in imgtagplus.tags module

## Concepts
- CLIP
- ONNX Runtime
- zero-shot image classification
- BPE tokenizer
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
