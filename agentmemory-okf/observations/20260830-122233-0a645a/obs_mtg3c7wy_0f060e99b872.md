---
type: file_write
title: Create GGUF download script
description: Writing a Python utility to download sharded HuggingFace models
resource: agentmemory://observation/obs_mtg3c7wy_0f060e99b872
tags: ["GGUF", "huggingface_hub", "sharded models", "Python automation", "file_write"]
timestamp: 2026-08-30T17:36:05.647332+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A Python script was created at /tmp/pve-llm/download_model.py to automate the downloading of specific GGUF model shards from HuggingFace. This utility is designed to handle sharded model architectures by pattern matching filenames.

## Facts
- Script uses huggingface_hub library for reliable and resumable downloads
- Supports downloading sharded GGUF files by matching a pattern
- Takes REPO, PATTERN, and optional OUTDIR as command line arguments
- Uses HfApi to list siblings and filter for matching GGUF shards

## Concepts
- GGUF
- huggingface_hub
- sharded models
- Python automation

## Files
- `/tmp/pve-llm/download_model.py`

_Importance: 5 · Confidence: 1_
