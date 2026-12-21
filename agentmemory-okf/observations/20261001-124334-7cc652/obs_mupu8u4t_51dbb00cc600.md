---
type: FileRead
title: Read CLIP ONNX tagger implementation in tagger.py
description: Reading lines 1-140 of imgtagplus/tagger.py to understand the tagging pipeline
resource: agentmemory://observation/obs_mupu8u4t_51dbb00cc600
tags: ["CLIP zero-shot classification", "ONNX Runtime inference", "BPE tokenizer", "embedding caching", "Python", "fileread"]
timestamp: 2026-10-01T17:58:55.372016+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent read the first 140 lines of tagger.py to understand how image tagging works. The module uses ONNX Runtime with a custom BPE tokenizer instead of transformers, plus embedding caching for tag vocabulary inference. This establishes the runtime and model-loading architecture that any edits must preserve.

## Facts
- tagger.py implements a CLIP-based zero-shot image tagger using ONNX Runtime and downloads/caches models locally on first use.
- Model source is Hugging Face repo Xenova/clip-vit-base-patch32, with vision model onnx/vision_model.onnx, text model onnx/text_model.onnx, and tokenizer.json.
- Pre-processing uses ImageNet normalisation with mean [0.48145466, 0.4578275, 0.40821073] and std [0.26862954, 0.26130258, 0.27577711], image size 224.
- CLIP tokenizer special IDs are SOT 49406 and EOT 49407, with a fixed context length of 77 tokens.
- Tag embeddings are computed in batches of 64 and cached under the prefix "clip_tag_embeddings"; logit scale is 100.0.
- A minimal custom _SimpleTokenizer BPE class loads tokenizer.json and avoids a heavy transformers dependency, encoding text lowercased with SOT/EOT and producing padded int64 batches of length 77.

## Concepts
- CLIP zero-shot classification
- ONNX Runtime inference
- BPE tokenizer
- embedding caching
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
