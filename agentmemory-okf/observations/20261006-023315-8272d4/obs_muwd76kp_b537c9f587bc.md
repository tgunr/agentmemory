---
type: FileRead
title: Read imgtagplus/tagger.py — CLIP ONNX image tagger
description: Post-tool-call observation after reading the tagger module
resource: agentmemory://observation/obs_muwd76kp_b537c9f587bc
tags: ["CLIP zero-shot classification", "ONNX Runtime inference", "BPE tokenizer", "CLIP ViT-B/32", "fileread"]
timestamp: 2026-10-06T07:36:07.940939+00:00
source: agentmemory
session_id: 20261006_023315_8272d4
importance: 4
confidence: 1
---
# Summary

Read the imgtagplus/tagger.py module, which implements a zero-shot image tagger using CLIP ViT-B/32 exported to ONNX. It bundles a lightweight BPE tokenizer to avoid the transformers dependency and handles model download/caching, image preprocessing, tag embedding computation, and similarity scoring. This is the core inference engine of the imgtagplus package.

## Facts
- File: imgtagplus/tagger.py — CLIP-based image tagger using ONNX Runtime
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32 on first use
- Uses vision_model.onnx, text_model.onnx, and tokenizer.json from the repo
- Image preprocessing: ImageNet normalisation with mean [0.48145466, 0.4578275, 0.40821073], std [0.26862954, 0.26130258, 0.27577711], size 224
- Contains _SimpleTokenizer: minimal BPE tokenizer avoiding heavy transformers dependency
- Token constants: SOT 49406, EOT 49407, context length 77, logit scale 100.0
- Performs zero-shot classification against tag vocabulary in imgtagplus.tags
- Tag embedding caching with prefix clip_tag_embeddings and batch size 64

## Concepts
- CLIP zero-shot classification
- ONNX Runtime inference
- BPE tokenizer
- CLIP ViT-B/32

## Files
- `imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
