---
type: FileRead
title: Read imgtagplus/tagger.py (CLIP ONNX image tagger)
description: First 80 of 340 lines; file is 13112 bytes
resource: agentmemory://observation/obs_mupxwzgu_fc42fa8cae43
tags: ["CLIP model", "ONNX Runtime", "zero-shot image classification", "BPE tokenizer", "imgtagplus", "fileread"]
timestamp: 2026-10-01T19:41:40.874583+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the header of imgtagplus/tagger.py, revealing a CLIP ViT-B/32 ONNX-based zero-shot image tagger with a custom lightweight BPE tokenizer. The file defines model constants, special token IDs, and ImageNet preprocessing parameters. Only the first 80 of 340 lines were returned, so the tagger class and inference logic remain unread.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Implements a CLIP-based zero-shot image tagger using ONNX Runtime
- Downloads CLIP ViT-B/32 ONNX model from Hugging Face repo Xenova/clip-vit-base-patch32
- Model files: onnx/vision_model.onnx, onnx/text_model.onnx, tokenizer.json
- Includes a minimal BPE tokenizer (_SimpleTokenizer) to avoid the heavy transformers dependency
- CLIP constants: IMAGE_SIZE=224, SOT_TOKEN=49406, EOT_TOKEN=49407, CONTEXT_LENGTH=77, LOGIT_SCALE=100.0
- ImageNet normalization mean/std values defined for preprocessing
- Read was truncated at line 80; continuation available at offset=81

## Concepts
- CLIP model
- ONNX Runtime
- zero-shot image classification
- BPE tokenizer
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
