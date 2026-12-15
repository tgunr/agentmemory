---
type: Search
title: Investigate llama.cpp Hugging Face cache location
description: Searching for environment variables governing -hf downloads
resource: agentmemory://observation/obs_mtsos5v3_5531627aaf3e
tags: ["LLAMA_CACHE", "HF_HUB_CACHE", "Hugging Face Hub cache", "llama.cpp", "search"]
timestamp: 2026-09-08T13:09:35.526858+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 3
confidence: 1
---
# Summary

The user searched for how llama.cpp handles model caching when using the Hugging Face integration. The results clarify that LLAMA_CACHE and HF_HUB_CACHE are the primary environment variables for managing these storage paths.

## Facts
- llama.cpp downloads via -hf use the standard Hugging Face Hub cache by default.
- The default cache path is typically ~/.cache/huggingface/hub on Linux/macOS.
- The LLAMA_CACHE environment variable defines the specific location for llama.cpp model caching.
- HF_HUB_CACHE can also be used to redirect Hugging Face hub downloads.

## Concepts
- LLAMA_CACHE
- HF_HUB_CACHE
- Hugging Face Hub cache
- llama.cpp

## Files
- `~/.cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
