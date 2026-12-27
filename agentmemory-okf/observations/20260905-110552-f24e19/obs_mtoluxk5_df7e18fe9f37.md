---
type: CommandRun
title: HF hub cache probe partially succeeds; scan_cache_dir API mismatch
description: bash python3 probe checking HF_HOME, model download, and cache size
resource: agentmemory://observation/obs_mtoluxk5_df7e18fe9f37
tags: ["huggingface_hub", "hf_hub_download", "scan_cache_dir", "HFCacheInfo", "MLX model caching", "commandrun"]
timestamp: 2026-09-05T16:36:41.172165+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

A diagnostic Python snippet confirmed the Hugging Face cache lives on the AI share and successfully located the Qwen3.5-4B-MLX-4bit config.json, but failed when trying to report total cache size because the HFCacheInfo object returned by scan_cache_dir has no total_size attribute. The cache layout and model presence are verified; only the size-reporting API call needs correction.

## Facts
- HF_HOME is /Volumes/AI/cache/huggingface
- hf_hub_download("mlx-community/Qwen3.5-4B-MLX-4bit", "config.json") resolved to /Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/config.json
- Resolved path starts with /Volumes/AI/cache/huggingface: True (on share)
- scan_cache_dir("/Volumes/AI/cache/huggingface/hub") raised AttributeError: 'HFCacheInfo' object has no attribute 'total_size'
- Bash pipeline exit code was 0 despite the Python traceback

## Concepts
- huggingface_hub
- hf_hub_download
- scan_cache_dir
- HFCacheInfo
- MLX model caching

## Files
- `/Volumes/AI/cache/huggingface/hub/models--mlx-community--Qwen3.5-4B-MLX-4bit/snapshots/32f3e8ecf65426fc3306969496342d504bfa13f3/config.json`

_Importance: 5 · Confidence: 1_
