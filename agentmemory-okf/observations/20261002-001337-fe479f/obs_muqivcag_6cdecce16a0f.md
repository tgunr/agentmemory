---
type: CommandRun
title: Explored hash_prefix_pattern and similar_file_hash usage
description: Searched imgtagplus for derived tag, hash prefix, and similarity references
resource: agentmemory://observation/obs_muqivcag_6cdecce16a0f
tags: ["hash prefix pattern", "similar_file_hash_pattern", "cosine similarity", "tag merge precedence", "commandrun"]
timestamp: 2026-10-02T05:28:16.117874+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Searched the imgtagplus codebase to understand how similar file hashing and derived tags work. Found that hash_prefix_pattern generates a glob-ish prefix from file hashes to bucket similar files, used in artifact tagging. Cosine similarity in tagger.py handles embedding-based similarity separately. The tag merging and taxonomy functions show how derived tags fit into the precedence system.

## Facts
- make_defined_tag defined at imgtagplus/tags.py:311
- hash_prefix_pattern defined at imgtagplus/tags.py:533 with default length FEEDBACK_HASH_PREFIX_LEN
- hash_prefix_pattern called at tags.py:596; result stored as artifact["similar_file_hash_pattern"] at line 598
- Cosine similarity used in imgtagplus/tagger.py:275-281 for text/image embedding matching
- tags.py:252 documents hash prefix as bucketing similar files; tags.py:534-536 docstring describes glob-ish prefix pattern
- Lines 642-700 of tags.py show merge_tags call and taxonomy_summary function with precedence: user_confirmed, user_override, user_unvetted, derived

## Concepts
- hash prefix pattern
- similar_file_hash_pattern
- cosine similarity
- tag merge precedence

## Files
- `imgtagplus/tags.py`
- `imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
