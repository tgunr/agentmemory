---
type: discovery
title: Inspect Hugging Face cache locations and volume mounts
description: Investigating where model weights are stored and checking environment configuration
resource: agentmemory://observation/obs_mtsp26nr_738751d0c9c2
tags: ["Hugging Face cache", "HF_HOME", "environment variables", "volume mounting", "discovery"]
timestamp: 2026-09-08T13:17:23.078715+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 4
confidence: 1
---
# Summary

The user inspected the filesystem to locate Hugging Face model caches and verify volume mounts. It was discovered that a large cache (134GB) exists on an external volume (/Volumes/AI), but no HF_HOME environment variable is currently configured in the user's shell profiles.

## Facts
- Hugging Face cache is located at /Volumes/AI/cache/huggingface
- The /Volumes/AI/cache/huggingface directory contains 134GB of data
- Specific models present in /Volumes/AI/cache/huggingface/hub: HTDemucs, bge-small-en-v1.5, Qwen3.5-4B-MLX-4bit, Qwen3.5-9B-4bit, Qwen3.8-27B
- Some models (HTDemucs, bge-small-en-v1.5, Qwen3.5 models) are also present in ~/.cache/huggingface/hub
- HF_HOME is not explicitly set in shell configuration files (~/.zshrc, etc.)

## Concepts
- Hugging Face cache
- HF_HOME
- environment variables
- volume mounting

## Files
- `/Volumes/AI/cache/huggingface`
- `/Volumes/AI/cache/huggingface/hub`
- `~/.cache/huggingface/hub`

_Importance: 4 · Confidence: 1_
