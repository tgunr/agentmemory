---
type: FileRead
title: Read tagger.py showing CLIP Tagger class and tokenizer
description: imgtagplus-fork /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py lines 121-208
resource: agentmemory://observation/obs_mupyrkvg_d968f222d344
tags: ["CLIP zero-shot image tagging", "ONNX Runtime inference sessions", "execution provider selection (CPU/CUDA/CoreML)", "text embedding caching", "byte-pair tokenizer with character fallback", "fileread"]
timestamp: 2026-10-01T20:05:28.293597+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the Tagger class definition and tokenizer helper in tagger.py, revealing the ONNX-based CLIP zero-shot tagging architecture, provider selection for CPU/CUDA/MPS, and the text-embedding precomputation caching flow. This is core architectural context for how the project performs image tagging.

## Facts
- File contains a byte-pair style tokenizer fallback: encodes each character individually when a piece is not in vocab, defaulting unknown chars to id 0.
- Tagger class is a zero-shot image tagger backed by CLIP models loaded via ONNX Runtime (onnxruntime).
- Tagger.__init__ downloads/caches visual, text, and tokenizer files from Hugging Face into ~/.cache/imgtagplus by default.
- ONNX execution providers selected by accelerator: CPUExecutionProvider default; CUDAExecutionProvider + CPU for cuda; CoreMLExecutionProvider + CPU for mps.
- precompute_tag_embeddings caches normalised text embeddings to disk and recomputes in batches of _TAG_EMBED_BATCH_SIZE, prefixing tags with 'a photo of '.
- Model files referenced: _VISUAL_MODEL_FILE, _TEXT_MODEL_FILE, _TOKENIZER_FILE.

## Concepts
- CLIP zero-shot image tagging
- ONNX Runtime inference sessions
- execution provider selection (CPU/CUDA/CoreML)
- text embedding caching
- byte-pair tokenizer with character fallback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
