---
type: FileRead
title: Read tagger.py image tagging implementation
description: Lines 241-340 of the CLIP-based tagger module
resource: agentmemory://observation/obs_mupvg0vx_e77d55da33d5
tags: ["CLIP tagging", "ONNX Runtime", "softmax scoring", "embedding normalization", "fileread"]
timestamp: 2026-10-01T18:32:30.330294+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

This section shows the core single-image tagging flow and supporting asset/cache helpers. It confirms the scoring behavior combines softmax ranking with threshold filtering and retains a best match for weak images.

## Facts
- tag_single_image accepts image_path, tags, threshold=0.25, and max_tags=20.
- It lazily precomputes tag embeddings, runs the visual ONNX session, extracts the CLS token for 3D outputs, and L2-normalizes the image embedding.
- Similarities are scaled by _LOGIT_SCALE, converted to softmax scores, ranked descending, and filtered by threshold while always keeping at least one best match.
- _ensure_file resolves model assets through huggingface_hub.hf_hub_download using _HF_REPO and self._model_dir as cache.
- _tag_embedding_cache_path keys cache files by the first 16 hex characters of SHA-256 over newline-joined tags.
- _load_image opens the image as RGB and begins resize/center-crop preprocessing.

## Concepts
- CLIP tagging
- ONNX Runtime
- softmax scoring
- embedding normalization

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
