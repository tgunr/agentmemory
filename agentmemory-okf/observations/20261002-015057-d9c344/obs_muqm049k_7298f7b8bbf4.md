---
type: FileRead
title: Read CLIP tagging taxonomy module
description: Post-tool read of /tmp/tags_view.py showing tag vocabulary and taxonomy contract
resource: agentmemory://observation/obs_muqm049k_7298f7b8bbf4
tags: ["CLIP zero-shot tagging", "tag vocabulary", "category taxonomy", "CRUD layer", "tag validation", "precedence merge", "feedback artifact", "fileread"]
timestamp: 2026-10-02T06:55:57.844909+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The read exposed a Python module that pairs a large CLIP-compatible tag vocabulary with taxonomy logic for category CRUD, validation, precedence merging, and correction feedback. It matters because the tag list and taxonomy contract likely drive image annotation and zero-shot tagging behavior.

## Facts
- File /tmp/tags_view.py is a Python module for curated CLIP zero-shot image tagging.
- It defines TAGS, a list of roughly 600 short phrases organized by category for matching against image embeddings.
- The docstring says the module also implements an editable-category CRUD layer defined by CATEGORY_TAXONOMY.md.
- The taxonomy contract covers five orthogonal axes, validation of user and analyzer tags, and a four-level precedence merge.
- It exposes feedback_for_future_scans as an artifact downstream consumers use to learn from human corrections.
- The read used limit 341 starting at line 1; visible content was truncated during the Objects category section.

## Concepts
- CLIP zero-shot tagging
- tag vocabulary
- category taxonomy
- CRUD layer
- tag validation
- precedence merge
- feedback artifact

## Files
- `/tmp/tags_view.py`

_Importance: 5 · Confidence: 1_
