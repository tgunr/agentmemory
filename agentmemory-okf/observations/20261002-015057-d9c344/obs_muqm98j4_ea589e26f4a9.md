---
type: Search
title: Search tagger.py for Tagger/CLIP tokenization patterns
description: Pattern matched class Tagger and tokenizer code in imgtagplus/tagger.py
resource: agentmemory://observation/obs_muqm98j4_ea589e26f4a9
tags: ["CLIP ONNX zero-shot image tagging", "ONNX Runtime execution providers", "Hugging Face model caching", "tokenizer subword fallback encoding", "Python Tagger class", "search"]
timestamp: 2026-10-02T07:03:03.276135+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

A code search for Tagger and embedding/tokenizer symbols in imgtagplus/tagger.py found the CLIP-based ONNX Tagger class and tokenizer fallback logic. The result is truncated but establishes the model-loading and tokenizer structure for further inspection.

## Facts
- Search in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py for "def tag_image|def embed|softmax|def tagger|class Tagger" returned total_count 152, reported as a lower bound, with results truncated.
- The file defines a Tagger class documented as a zero-shot image tagger backed by CLIP (ONNX).
- Tagger.__init__ accepts optional model_dir and accelerator; model_dir defaults to Path.home() / ".cache" / "imgtagplus" and is created with parents=True, exist_ok=True.
- Tagger.__init__ imports onnxruntime as ort lazily/deferred so import errors are clear.
- Tagger.__init__ ensures files _VISUAL_MODEL_FILE, _TEXT_MODEL_FILE, and _TOKENIZER_FILE, downloading/caching them from Hugging Face on first run.
- The shown tokenizer code uses a self._vocab mapping, encodes subword pieces with tok_id lookup, and falls back to character-level encoding using self._vocab.get(ch, 0) when a piece is missing.
- Search results were truncated at the displayed lines; offset=50 or a narrower pattern/file_glob can reveal more matches.

## Concepts
- CLIP ONNX zero-shot image tagging
- ONNX Runtime execution providers
- Hugging Face model caching
- tokenizer subword fallback encoding
- Python Tagger class

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
