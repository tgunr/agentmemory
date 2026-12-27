---
type: CommandRun
title: Inspected CLIP tag_image and _tag_with dispatch logic
description: imgtagplus-fork repository, tagger.py lines 240-300 and app.py _tag_with
resource: agentmemory://observation/obs_muqkih4k_5d03a5f846a9
tags: ["CLIP image tagging", "cosine similarity", "embedding L2 normalization", "Florence-2 VLM", "model dispatch", "commandrun"]
timestamp: 2026-10-02T06:14:15.090802+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Read the core tagging implementation to understand how images are scored against candidate tags. The CLIP path normalizes image and text embeddings, computes scaled cosine similarity, ranks via softmax, and thresholds results. The app-level _tag_with function branches between CLIP-style taggers (pass tags/threshold) and Florence-2 VLMs (ignore tags/threshold), indicating the codebase supports multiple VLM backends with a unified interface.

## Facts
- tag_image in imgtagplus/tagger.py precomputes tag embeddings if missing, loads image, runs ONNX visual session, and handles alternate input name "pixel_values"
- Embedding extraction takes CLS token (index 0) when output is 3D, then L2-normalizes before cosine similarity against text embeddings
- Similarity logits scaled by _LOGIT_SCALE (~100, CLIP temperature approximation); softmax used for ranking, threshold applied to softmax scores; results sorted descending, capped at max_tags
- Early-break threshold rule keeps first match even if weak, preventing empty results
- _tag_with in imgtagplus/app.py (line 136) dispatches: if tagger has precompute_tag_embeddings, calls tag_image(tags=TAGS, threshold=args.threshold, max_tags=args.max_tags); otherwise calls tag_image(image_path, max_tags=args.max_tags)
- Two-tagging paths: CLIP uses tags/threshold; Florence-2 VLMs ignore tags and threshold

## Concepts
- CLIP image tagging
- cosine similarity
- embedding L2 normalization
- Florence-2 VLM
- model dispatch

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
