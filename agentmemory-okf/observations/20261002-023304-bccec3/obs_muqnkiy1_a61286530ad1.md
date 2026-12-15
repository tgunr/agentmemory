---
type: FileRead
title: Read tagger.py implementation
description: Analyzing the CLIP-based image tagger core logic
resource: agentmemory://observation/obs_muqnkiy1_a61286530ad1
tags: ["CLIP (Contrastive Language-Image Pre-training)", "ONNX Runtime", "BPE Tokenizer", "Zero-shot classification", "Byte-Pair Encoding", "fileread"]
timestamp: 2026-10-02T07:39:49.606630+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 6
confidence: 1
---
# Summary

The file contains the core logic for an image tagging system that uses CLIP models via ONNX. It includes a lightweight BPE tokenizer implementation designed to minimize dependencies by manually parsing the Hugging Face tokenizer JSON.

## Facts
- Uses ONNX Runtime for CLIP ViT-B/32 inference
- Downloads models from Hugging Face repo: Xenova/clip-vit-base-patch32
- Implements a custom _SimpleTokenizer to avoid heavy transformers dependency
- Tokenizer uses BPE (Byte-Pair Encoding) and reads from tokenizer.json
- Standard CLIP image normalization (Mean/STD) is applied
- Supports batch embedding of tags with _TAG_EMBED_BATCH_SIZE = 64

## Concepts
- CLIP (Contrastive Language-Image Pre-training)
- ONNX Runtime
- BPE Tokenizer
- Zero-shot classification
- Byte-Pair Encoding

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 6 · Confidence: 1_
