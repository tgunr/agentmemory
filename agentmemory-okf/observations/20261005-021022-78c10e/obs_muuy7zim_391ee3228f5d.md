---
type: FileRead
title: Read first 80 lines of imgtagplus/tagger.py
description: CLIP-based image tagger module using ONNX Runtime
resource: agentmemory://observation/obs_muuy7zim_391ee3228f5d
tags: ["CLIP ONNX Runtime", "zero-shot image tagging", "BPE tokenizer", "ONNX model caching", "imgtagplus", "fileread"]
timestamp: 2026-10-05T07:49:05.035937+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Read the header and tokenizer section of tagger.py, which implements a CLIP-based zero-shot image tagger using ONNX Runtime. The file downloads and caches the CLIP ViT-B/32 model locally on first use, includes a minimal BPE tokenizer to avoid the transformers dependency, and defines constants for model files, image preprocessing, and tokenization. Only the first 80 of 340 lines were retrieved.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py
- File size: 13112 bytes, total lines: 340, truncated at line 80
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Performs zero-shot classification against tag vocabulary defined in imgtagplus.tags
- Image preprocessing: 224x224 resize with ImageNet mean/std normalization
- Contains _SimpleTokenizer class - minimal BPE tokenizer avoiding heavy transformers dependency
- CLIP tokenizer constants: SOT=49406, EOT=49407, context_length=77
- Other constants: _TAG_EMBED_BATCH_SIZE=64, _TAG_EMBED_CACHE_PREFIX="clip_tag_embeddings", _LOGIT_SCALE=100.0

## Concepts
- CLIP ONNX Runtime
- zero-shot image tagging
- BPE tokenizer
- ONNX model caching
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
