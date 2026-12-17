---
type: file_write
title: Created git merge analysis script
description: Writing a utility to classify changes during a merge conflict/resolution
resource: agentmemory://observation/obs_mxhr0mj6_50b7b4507cc9
tags: ["git merge analysis", "three-way merge", "git diff --no-index", "blob comparison", "file_write"]
timestamp: 2026-12-10T16:05:31.026356+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A Python script was created to automate the classification of file changes during a git merge. This allows for identifying whether changes from either side were dropped or if they were hand-resolved (mixed).

## Facts
- Script path: /tmp/hermes-verify-classify.py
- Analyzes merge state by comparing HEAD, MERGE_HEAD, and merge-base
- Uses git rev-parse, show, and merge-base to inspect blobs
- Classifies file states: MISSING FROM INDEX, same as both, OURS, THEIRS, or MIXED
- Calculates line diff statistics using git diff --no-index and temp files

## Concepts
- git merge analysis
- three-way merge
- git diff --no-index
- blob comparison

## Files
- `/tmp/hermes-verify-classify.py`

_Importance: 5 · Confidence: 1_
