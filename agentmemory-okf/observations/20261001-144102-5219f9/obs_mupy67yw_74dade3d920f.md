---
type: FileRead
title: CLIP ONNX image tagger implementation read
description: Read tagger.py showing model constants and custom BPE tokenizer
resource: agentmemory://observation/obs_mupy67yw_74dade3d920f
tags: ["CLIP image tagging", "ONNX Runtime inference", "BPE tokenizer", "zero-shot classification", "Python", "fileread"]
timestamp: 2026-10-01T19:48:51.794447+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the tagger.py module which implements a CLIP ViT-B/32 image tagger backed by ONNX Runtime. It includes a minimal BPE tokenizer to avoid the transformers dependency and defines model artifacts, preprocessing constants, and tokenizer special tokens for zero-shot classification against a tag vocabulary.

## Facts
- File implements CLIP-based zero-shot image tagger using ONNX Runtime
- Model sourced from Hugging Face repo Xenova/clip-vit-base-patch32
- Uses ONNX artifacts: vision_model.onnx, text_model.onnx, tokenizer.json
- Image preprocessing: 224x224 resize with ImageNet normalization
- Custom _SimpleTokenizer class avoids heavy transformers dependency
- Tokenizer constants: SOT 49406, EOT 49407, context length 77
- Logit scale 100.0, tag embedding batch size 64

## Concepts
- CLIP image tagging
- ONNX Runtime inference
- BPE tokenizer
- zero-shot classification
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
