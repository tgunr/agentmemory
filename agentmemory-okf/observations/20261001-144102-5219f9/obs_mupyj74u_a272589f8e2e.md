---
type: FileRead
title: Read tagger.py: CLIP-based ONNX image tagger
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupyj74u_a272589f8e2e
tags: ["CLIP ViT-B/32", "ONNX Runtime", "zero-shot image classification", "BPE tokenizer", "Hugging Face model caching", "fileread"]
timestamp: 2026-10-01T19:58:57.242361+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the tagger.py module which implements a CLIP-based zero-shot image tagger using ONNX Runtime. The file contains a minimal BPE tokenizer to avoid the transformers dependency, loads ONNX vision and text models from Hugging Face, and encodes images and tags for similarity-based classification. Key constants for preprocessing, tokenization, and caching are defined at module level.

## Facts
- File implements CLIP ViT-B/32 image tagging using ONNX Runtime, downloading model from Hugging Face repo "Xenova/clip-vit-base-patch32" on first use
- Uses ONNX model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Includes minimal BPE tokenizer (_SimpleTokenizer) to avoid heavy transformers dependency, with SOT token 49406, EOT token 49407, context length 77
- CLIP preprocessing: ImageNet normalization mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], image size 224
- Performs zero-shot classification against tag vocabulary defined in imgtagplus.tags; logit scale 100.0; tag embedding batch size 64
- Tag embedding cache prefix is "clip_tag_embeddings"

## Concepts
- CLIP ViT-B/32
- ONNX Runtime
- zero-shot image classification
- BPE tokenizer
- Hugging Face model caching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
