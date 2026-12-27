---
type: Search
title: Grep exploration of similar-file hashing and tempfile usage
description: imgtagplus-fork tags.py, tagger.py, converter.py
resource: agentmemory://observation/obs_muqids9h_1af755912b45
tags: ["similar file hashing bucketing", "cosine similarity embeddings", "tempfile.mkdtemp rasterization", "search"]
timestamp: 2026-10-02T05:14:37.011208+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Ran grep to explore the codebase for similar-file bucketing, cosine similarity, and temp directory usage. Found that tags.py implements hash-prefix bucketing for similar files via hash_prefix_pattern and similar_file_hash_pattern, tagger.py uses cosine similarity for image-text embedding matching, and converter.py creates temporary directories via tempfile.mkdtemp for SVG and DXF rasterization.

## Facts
- Workdir: /Users/davec/Desktop/DXF/imgtagplus-fork
- imgtagplus/tags.py line 533: hash_prefix_pattern(file_hash, length) returns a glob-ish prefix pattern bucketing files with a similar hash
- imgtagplus/tags.py line 598: build_feedback_artifact sets artifact["similar_file_hash_pattern"] = pattern
- imgtagplus/tagger.py lines 275-281: cosine similarity computed between image embeddings and text embeddings with logit scaling
- imgtagplus/converter.py imports tempfile and uses tempfile.mkdtemp(prefix="imgtagplus-svg-") at line 190 and prefix="imgtagplus-dxf-" at line 246 for vector rasterization
- tags.py defines functions normalize_key, label_for, validate_axis_key, validate_value_key, validate_confidence, make_derived_tag, make_user_tag, make_deletion, make_override, merge_tags, merge_sidecar, iter_axis_values, taxonomy_summary

## Concepts
- similar file hashing bucketing
- cosine similarity embeddings
- tempfile.mkdtemp rasterization

## Files
- `imgtagplus/tags.py`
- `imgtagplus/tagger.py`
- `imgtagplus/converter.py`

_Importance: 4 · Confidence: 1_
