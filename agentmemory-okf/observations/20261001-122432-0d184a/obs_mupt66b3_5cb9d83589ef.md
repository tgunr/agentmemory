---
type: Search
title: Found HF model repo references and revision pinning in tagger.py and vlm.py
description: Searched Python files for Xenova, MODEL_REVISIONS, from_pretrained, hf_hub patterns
resource: agentmemory://observation/obs_mupt66b3_5cb9d83589ef
tags: ["Hugging Face Hub model downloading", "model revision pinning", "FLORENCE_MODEL_REVISIONS", "ONNX_MODEL_REVISIONS", "hf_hub_download", "search"]
timestamp: 2026-10-01T17:28:51.564918+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 5
confidence: 1
---
# Summary

A file search across the imgtagplus Python package located model-loading code: tagger.py references the Xenova CLIP ONNX repo and downloads assets via huggingface_hub.hf_hub_download, while vlm.py defines pinned revision dictionaries for Florence-2 base/large models to prevent trust_remote_code from floating to latest remote state. Results were truncated, indicating additional matches exist.

## Facts
- tagger.py line 22: _HF_REPO = "Xenova/clip-vit-base-patch32" hosts ONNX-exported CLIP ViT-B/32
- tagger.py lines 305-310 uses hf_hub_download from huggingface_hub with repo_id=_HF_REPO and cache_dir
- vlm.py lines 20-23: FLORENCE_MODEL_REVISIONS pins microsoft/Florence-2 base (5ca5edf5...) and large (21a599d4...) commit hashes
- vlm.py lines 26-29: ONNX_MODEL_REVISIONS maps onnx-community/Florence-2 base-ft and large-ft to refs/pr/1
- Search results truncated; total_count 74 is a lower bound, more matches exist beyond offset 30

## Concepts
- Hugging Face Hub model downloading
- model revision pinning
- FLORENCE_MODEL_REVISIONS
- ONNX_MODEL_REVISIONS
- hf_hub_download

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/vlm.py`

_Importance: 5 · Confidence: 1_
