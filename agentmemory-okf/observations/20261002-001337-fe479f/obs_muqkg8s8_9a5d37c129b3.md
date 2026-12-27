---
type: CommandRun
title: Inspected derived-tag threshold and Tagger API
description: Grep in imgtagplus-fork for derived-tag logic and Tagger methods
resource: agentmemory://observation/obs_muqkg8s8_9a5d37c129b3
tags: ["derived tags", "confidence threshold", "Tagger class", "tokenizer", "image tagging", "tag embedding cache", "commandrun"]
timestamp: 2026-10-02T06:12:30.966344+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected derived-tag generation/classification logic and the Tagger class structure. It confirmed the derived-tag confidence cutoff is 0.25 and is exposed in configuration, while Tagger includes a tokenizer and image tagging/embedding-cache helpers.

## Facts
- Repository path is /Users/davec/Desktop/DXF/imgtagplus-fork.
- The search targeted make_derived_tag, classify_image, axis-predict/predict-axis patterns, and DERIVED_CONFIDENCE_THRESHOLD.
- imgtagplus/tags.py defines DERIVED_CONFIDENCE_THRESHOLD as a float equal to 0.25 at line 250.
- The tags.py docstring at line 432 states derived_tags are suppressed below DERIVED_CONFIDENCE_THRESHOLD.
- At tags.py line 504, a derived tag is kept when confidence meets or exceeds DERIVED_CONFIDENCE_THRESHOLD.
- At tags.py line 680, the configuration exposes a key named derived_confidence_threshold.
- imgtagplus/tagger.py defines _SimpleTokenizer at line 45 with __init__, encode, tokenize, and _bpe methods.
- imgtagplus/tagger.py defines Tagger at line 138 with __init__, precompute_tag_embeddings, tag_image, _ensure_file, _tag_embedding_cache_path, and _load_image methods.

## Concepts
- derived tags
- confidence threshold
- Tagger class
- tokenizer
- image tagging
- tag embedding cache

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 2 · Confidence: 1_
