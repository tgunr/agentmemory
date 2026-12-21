---
type: CommandRun
title: Hugging Face hub cache size check
description: Scanned /Volumes/AI/cache/huggingface/hub for disk usage
resource: agentmemory://observation/obs_mtolv2bg_c89c27956322
tags: ["Hugging Face hub cache", "scan_cache_dir", "disk usage monitoring", "commandrun"]
timestamp: 2026-09-05T16:36:47.341743+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Ran a Python script using huggingface_hub.scan_cache_dir to inspect the local Hugging Face hub cache. The cache at /Volumes/AI/cache/huggingface/hub contains 5 repositories totaling 64.8 GB on disk. This matters for capacity planning and cache management on the AI volume.

## Facts
- Cache directory: /Volumes/AI/cache/huggingface/hub
- Total size: 64.8 GB across 5 repos
- Used huggingface_hub.scan_cache_dir via Python one-liner
- Command exited with code 0, no errors

## Concepts
- Hugging Face hub cache
- scan_cache_dir
- disk usage monitoring

## Files
- `/Volumes/AI/cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
