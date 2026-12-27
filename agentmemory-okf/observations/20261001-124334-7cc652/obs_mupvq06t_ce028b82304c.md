---
type: FileRead
title: Read CLIP ONNX image tagger module
description: Inspected first 120 lines of imgtagplus/tagger.py in the imgtagplus-fork repository
resource: agentmemory://observation/obs_mupvq06t_ce028b82304c
tags: ["ONNX Runtime", "CLIP ViT-B/32", "zero-shot classification", "BPE tokenizer", "image preprocessing", "fileread"]
timestamp: 2026-10-01T18:40:15.984727+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The read exposed the initialization and core tokenizer design of the project's ONNX CLIP tagger. It establishes external model/cache layout and preprocessing constants, while later implementation details remain unseen because the output was truncated.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py lines 1-120 with limit 120 and offset 1.
- The module implements a CLIP-based image tagger using ONNX Runtime, downloading and caching the CLIP ViT-B/32 ONNX model on first use and performing zero-shot classification against the tag vocabulary in imgtagplus.tags.
- It references Hugging Face repo Xenova/clip-vit-base-patch32 with ONNX files onnx/vision_model.onnx and onnx/text_model.onnx plus tokenizer.json.
- Constants include 224x224 input size, ImageNet normalization mean [0.48145466, 0.4578275, 0.40821073] and std [0.26862954, 0.26130258, 0.27577711], SOT token 49406, EOT token 49407, context length 77, logit scale 100.0, and tag-embedding batch size 64 with cache prefix clip_tag_embeddings.
- A minimal _SimpleTokenizer parses tokenizer.json vocabulary and merges and provides encode/tokenize methods, avoiding a heavy transformers dependency; tokenize returns a padded int64 array of shape batch by 77.
- The visible code includes BPE logic that appends a word-end marker to the final token, but the file output was truncated after line 120.

## Concepts
- ONNX Runtime
- CLIP ViT-B/32
- zero-shot classification
- BPE tokenizer
- image preprocessing

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 2 · Confidence: 1_
