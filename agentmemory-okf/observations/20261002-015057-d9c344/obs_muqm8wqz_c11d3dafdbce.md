---
type: Search
title: Inspected tagger.py tokenizer constants and _SimpleTokenizer class
description: Search for "def |TAGS" in imgtagplus/tagger.py returned 205 matches, truncated
resource: agentmemory://observation/obs_muqm8wqz_c11d3dafdbce
tags: ["CLIP tokenizer", "BPE tokenization", "tokenizer.json", "numpy padding", "tag embeddings", "search"]
timestamp: 2026-10-02T07:02:48.007780+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

A search was run to locate function definitions and TAGS-related content in the imgtagplus tagger module. The visible portion reveals a lightweight CLIP text tokenizer implementation, which matters for understanding how tag embeddings and CLIP inference are handled without external model libraries.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py
- Module constants include _EOT_TOKEN = 49407, _CONTEXT_LENGTH = 77, _TAG_EMBED_BATCH_SIZE = 64, _TAG_EMBED_CACHE_PREFIX = "clip_tag_embeddings", and _LOGIT_SCALE = 100.0.
- _SimpleTokenizer is a minimal BPE tokenizer that reads a Hugging Face tokenizer.json to avoid a heavy transformers dependency.
- __init__ loads model.vocab into _vocab and model.merges into _merges plus _bpe_ranks mapping merge pairs to indices.
- encode lowercases and strips text, wraps tokens with _SOT_TOKEN and _EOT_TOKEN, and applies BPE per word.
- tokenize builds a padded np.int64 array of shape (len(texts), _CONTEXT_LENGTH).
- Results were truncated at 205 matches; more are available with offset=50 or a narrower pattern.

## Concepts
- CLIP tokenizer
- BPE tokenization
- tokenizer.json
- numpy padding
- tag embeddings

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
