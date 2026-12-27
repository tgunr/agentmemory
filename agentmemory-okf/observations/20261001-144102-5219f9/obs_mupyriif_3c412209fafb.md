---
type: FileRead
title: Read CLIP image tagger source (tagger.py)
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
resource: agentmemory://observation/obs_mupyriif_3c412209fafb
tags: ["CLIP ViT-B/32", "ONNX Runtime", "zero-shot image tagging", "BPE tokenizer", "fileread"]
timestamp: 2026-10-01T20:05:25.225001+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the tagger.py module, which is the core CLIP image tagging implementation. It defines model file paths, normalization constants, a lightweight BPE tokenizer, and configuration for zero-shot classification against the tag vocabulary in imgtagplus.tags. This establishes how images are embedded and compared to text tags via ONNX Runtime.

## Facts
- File implements a CLIP-based zero-shot image tagger using ONNX Runtime.
- Downloads CLIP ViT-B/32 ONNX models from HF repo Xenova/clip-vit-base-patch32 on first use and caches locally.
- Uses a minimal BPE _SimpleTokenizer to avoid heavy transformers dependency; SOT=49406, EOT=49407, context length=77.
- Image preprocessing: 224x224 with ImageNet/CLIP normalization (_MEAN, _STD); logit scale 100.0; tag embedding batch size 64.
- Read truncated after line ~96; covers tokenizer internals and module-level constants.

## Concepts
- CLIP ViT-B/32
- ONNX Runtime
- zero-shot image tagging
- BPE tokenizer

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
