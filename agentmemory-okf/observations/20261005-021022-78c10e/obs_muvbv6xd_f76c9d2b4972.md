---
type: FileRead
title: Read tag_image method in tagger.py
description: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py lines 240-299
resource: agentmemory://observation/obs_muvbv6xd_f76c9d2b4972
tags: ["image tagging", "CLIP embeddings", "cosine similarity", "ONNX inference", "softmax ranking", "fileread"]
timestamp: 2026-10-05T14:11:02.735672+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

Read the tag_image implementation from tagger.py, which performs CLIP-style zero-shot image tagging. The method loads an image, runs ONNX inference to obtain a visual embedding, normalises it, computes cosine similarity against precomputed tag embeddings, applies a temperature-scaled softmax for ranking, and returns tagged results filtered by threshold and capped at max_tags while guaranteeing at least one result.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py, 340 total lines, 13112 bytes
- Method tag_image(image_path: Path, tags: list[str], threshold: float = 0.25, max_tags: int = 20) -> list[tuple[str, float]]
- Precomputes tag embeddings via precompute_tag_embeddings if self._text_embeds is None
- Runs ONNX visual session (_vis_session.run) to get image embedding, supplies pixel_values alias if needed
- Extracts CLS token (img_embed[:, 0, :]) when embedding is 3D, then L2-normalises
- Computes cosine similarity against text embeddings, scales logits by _LOGIT_SCALE (~100, CLIP temperature approximation)
- Uses softmax for ranking but sigmoid-like thresholding; keeps best match even if below threshold to avoid empty results
- Returns (tag, score) tuples sorted by descending confidence, capped at max_tags

## Concepts
- image tagging
- CLIP embeddings
- cosine similarity
- ONNX inference
- softmax ranking

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
