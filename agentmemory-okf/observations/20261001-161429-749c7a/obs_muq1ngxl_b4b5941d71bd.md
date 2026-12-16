---
type: CommandRun
title: Search for similarity logic and metadata tests
description: Analyzing tagger implementation and metadata test coverage
resource: agentmemory://observation/obs_muq1ngxl_b4b5941d71bd
tags: ["cosine similarity", "CLIP temperature scaling", "XMP metadata", "sidecar files", "embedding dot product", "commandrun"]
timestamp: 2026-10-01T21:26:15.413732+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The command searched for keywords related to priors and similarity to locate core tagging logic. It also inspected the structure of metadata tests to understand how XMP sidecar files are validated.

## Facts
- imgtagplus/tagger.py uses cosine similarity for embedding comparison: (img_embed @ self._text_embeds.T)[0]
- Similarity logits are scaled by a constant _LOGIT_SCALE, approximating CLIP's learned temperature.
- tests/test_metadata.py contains extensive tests for XMP sidecar operations, including merging, overwriting, and malformed XML handling.

## Concepts
- cosine similarity
- CLIP temperature scaling
- XMP metadata
- sidecar files
- embedding dot product

## Files
- `imgtagplus/tagger.py`
- `tests/test_metadata.py`

_Importance: 4 · Confidence: 1_
