---
type: discovery
title: HuggingFace cache located at ~/.cache/huggingface
description: HF_HOME and HF_HUB_CACHE env vars unset
resource: agentmemory://observation/obs_mtokubh8_67b20c44459f
tags: ["HuggingFace cache", "environment variables", "discovery"]
timestamp: 2026-09-05T16:08:12.936331+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 2
confidence: 1
---
# Summary

Inspected the filesystem for HuggingFace cache locations. Found the cache at ~/.cache/huggingface (with hub and xet subdirectories) and confirmed neither HF_HOME nor HF_HUB_CACHE is set, so the default path is in use. Useful context for any model download or cache-related operations.

## Facts
- ~/.cache/huggingface exists with hub/ and xet/ subdirectories
- ~/Library/Caches/huggingface does not exist
- HF_HOME and HF_HUB_CACHE environment variables are unset
- stored_tokens and token files present in ~/.cache/huggingface

## Concepts
- HuggingFace cache
- environment variables

## Files
- `~/.cache/huggingface`

_Importance: 2 · Confidence: 1_
