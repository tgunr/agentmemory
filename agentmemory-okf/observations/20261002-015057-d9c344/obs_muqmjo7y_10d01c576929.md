---
type: CommandRun
title: Inspect imgtagplus tagging and persistence logic
description: Read app.py lines 100-185 and _tag_with function in imgtagplus-fork
resource: agentmemory://observation/obs_muqmjo7y_10d01c576929
tags: ["image tagging", "sidecar persistence", "CLIP", "Florence-2", "user override feedback", "commandrun"]
timestamp: 2026-10-02T07:11:10.171183+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

The agent inspected imgtagplus/app.py to understand the tagging dispatch and feedback persistence flow. It confirmed that _tag_with handles different tagger backends (CLIP vs Florence-2) and that user confirmations/overrides are written to sidecar files with file hashes. A search for feedback indexing patterns returned no visible matches due to truncation.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Function _tag_with defined at line 136 in imgtagplus/app.py
- _tag_with dispatches on tagger.precompute_tag_embeddings: CLIP-style taggers receive tags, threshold, and max_tags; others receive only max_tags
- write_tag_sidecar persists user_tags, user_overrides, and file_hash (computed via compute_file_hash if missing)
- _prompt_on_error supports interactive Y/n prompt with timeout, silent mode, and --continue-on-error behavior
- Grep for similar_file_hash_pattern, feedback_index, FEEDBACK_INDEX returned truncated/inconclusive results

## Concepts
- image tagging
- sidecar persistence
- CLIP
- Florence-2
- user override feedback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
