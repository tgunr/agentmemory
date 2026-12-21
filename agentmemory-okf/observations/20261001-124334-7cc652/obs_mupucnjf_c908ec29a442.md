---
type: FileRead
title: Read tagger.py showing CLIP tokenizer and Tagger class
description: imgtagplus-fork img tagging library, lines 81-173
resource: agentmemory://observation/obs_mupucnjf_c908ec29a442
tags: ["CLIP tokenizer", "byte-pair encoding", "ONNX Runtime", "zero-shot image tagging", "fileread"]
timestamp: 2026-10-01T18:01:53.448835+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read a section of tagger.py containing the CLIP tokenizer's batch encoding and BPE internals, plus the Tagger class constructor. The Tagger loads CLIP visual and text models from Hugging Face into an ONNX Runtime session with configurable execution providers. This establishes the core inference architecture for the zero-shot image tagger.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Lines 81-86 show batch tokenization into a padded int64 array using _CONTEXT_LENGTH
- Lines 90-131 implement _bpe byte-pair encoding with CLIP end-of-word marker </w>
- Tagger class defined at line 138 as a zero-shot image tagger backed by CLIP ONNX
- Tagger.__init__ uses deferred import of onnxruntime to surface clear import errors
- Default model cache directory is ~/.cache/imgtagplus
- Model files are downloaded from Hugging Face and cached after first run
- ONNX session providers support CPU, CUDA, and CoreML (MPS accelerator)

## Concepts
- CLIP tokenizer
- byte-pair encoding
- ONNX Runtime
- zero-shot image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
