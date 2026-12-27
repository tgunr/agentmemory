---
type: FileRead
title: Read tagger.py CLIP image tagging implementation
description: Inspected lines 241 onward of imgtagplus/tagger.py for image tagging logic
resource: agentmemory://observation/obs_mupvqe0a_84b481ffaa77
tags: ["CLIP image tagging", "ONNX Runtime", "Hugging Face Hub", "image embeddings", "cosine similarity", "softmax ranking", "embedding cache", "fileread"]
timestamp: 2026-10-01T18:40:33.894756+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The read exposed the core CLIP tagging and embedding-caching helpers in imgtagplus/tagger.py. It shows how images are processed through an ONNX visual session, compared with text embeddings via cosine similarity and softmax, and cached by tag vocabulary hash. This is useful for understanding tag scoring, thresholding, and asset loading behavior.

## Facts
- File is /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py, lines 241 onward.
- The visible method accepts self, image_path, tags, threshold default 0.25, and max_tags default 20, returning list of (tag, score) tuples.
- It precomputes tag embeddings via precompute_tag_embeddings when self._text_embeds is None, then loads the image with _load_image.
- It runs an ONNX visual session, supplying the image under the first input name and under pixel_values when that input exists and differs, then takes outputs[0] as float32.
- If the embedding has 3 dimensions, it selects the CLS token with img_embed[:, 0, :], then L2-normalizes with a 1e-8 epsilon guard.
- Cosine similarity is computed against text embeddings and scaled by _LOGIT_SCALE; softmax probabilities are used for ranking and thresholding.
- Results are sorted by descending softmax score, capped at max_tags, and stop when score is below threshold unless no result has been kept yet, preserving the best match on weak images.
- _ensure_file downloads CLIP assets with huggingface_hub.hf_hub_download using _HF_REPO, the relative filename, and self._model_dir as cache_dir.
- _tag_embedding_cache_path derives a SHA-256 digest of newline-joined tags, takes the first 16 hex characters, and builds a .npy path using _TAG_EMBED_CACHE_PREFIX in the model directory.
- _load_image opens the path with PIL, converts to RGB, and resizes with a centre crop using _IMAGE_SIZE.

## Concepts
- CLIP image tagging
- ONNX Runtime
- Hugging Face Hub
- image embeddings
- cosine similarity
- softmax ranking
- embedding cache

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 3 · Confidence: 1_
