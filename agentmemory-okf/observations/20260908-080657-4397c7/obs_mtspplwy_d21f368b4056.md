---
type: file_edit
title: Update ml-model-storage documentation
description: Refining model cache paths and migration workflows
resource: agentmemory://observation/obs_mtspplwy_d21f368b4056
tags: ["ML model cache management", "HF_HOME", "cache migration", "symlinking", "rsync deduplication", "file_edit"]
timestamp: 2026-09-08T13:35:35.970345+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 5
confidence: 1
---
# Summary

Updated the ml-model-storage skill documentation to include specific llama.cpp cache behaviors and a safer, more robust rsync-based migration strategy for handling stale local caches via symlinking.

## Facts
- Added llama.cpp cache details: uses HF_HOME/HF_HUB_CACHE or ~/.cache/huggingface/hub; warned against redundant LLAMA_CACHE.
- Added detailed stale-cache cleanup procedure: rsync into destination, verify blob sizes, then symlink back to avoid duplicates.
- Included instruction to exclude /.locks/ during file list diffing during migration.

## Concepts
- ML model cache management
- HF_HOME
- cache migration
- symlinking
- rsync deduplication

## Files
- `ml-model-storage`

_Importance: 5 · Confidence: 1_
