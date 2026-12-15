---
type: FileRead
title: Read tagger.py implementation
description: Examining the Tagger class and CLIP integration
resource: agentmemory://observation/obs_mupy1bxe_e4e7f4a2c963
tags: ["CLIP (Contrastive Language-Image Pre-training)", "ONNX Runtime", "Zero-shot learning", "Text embeddings", "Tokenization", "Execution providers (CUDA, MPS)", "fileread"]
timestamp: 2026-10-01T19:45:03.648200+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

The user read a portion of tagger.py to understand how the CLIP models are loaded and how text embeddings are processed. This reveals the architectural dependency on ONNX Runtime and the specific prompting strategy used for zero-shot tagging.

## Facts
- The Tagger class uses CLIP via ONNX Runtime for zero-shot image tagging.
- Supports CPU, CUDA, and MPS (CoreML) execution providers.
- Uses a _SimpleTokenizer for text processing with a character-level fallback mechanism.
- Implements pre-computation and caching of normalized text embeddings for tag lists.
- Adds the prompt prefix "a photo of " to tags to optimize CLIP performance.

## Concepts
- CLIP (Contrastive Language-Image Pre-training)
- ONNX Runtime
- Zero-shot learning
- Text embeddings
- Tokenization
- Execution providers (CUDA, MPS)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
