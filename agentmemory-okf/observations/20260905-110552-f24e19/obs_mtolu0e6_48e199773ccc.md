---
type: CommandRun
title: Copied HTDemucs model to shared Hugging Face cache on /Volumes/AI
description: rsync from ~/.cache/huggingface/hub to /Volumes/AI/cache/huggingface/hub/ followed by cache scan verification
resource: agentmemory://observation/obs_mtolu0e6_48e199773ccc
tags: ["Hugging Face cache", "HF_HOME", "rsync model copy", "scan_cache_dir", "HTDemucs audio separation model", "shared model storage", "commandrun"]
timestamp: 2026-09-05T16:35:58.184600+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The HTDemucs model (adefossez/HTDemucs, ~80MB) was rsynced from the user's local Hugging Face cache into the shared cache on the /Volumes/AI volume. A scan_cache_dir call with HF_HOME pointing at the shared hub verified the model is present alongside the existing LLM repos (Qwen3.8-27B, Qwen3.5-4B/9B MLX quantized, bge-small-en-v1.5). This consolidates model storage so HTDemucs can be loaded from the shared cache.

## Facts
- Source dir: ~/.cache/huggingface/hub/models--adefossez--HTDemucs
- Destination dir: /Volumes/AI/cache/huggingface/hub/
- rsync copied 84036979 bytes (~80M, total size 84025629) in under a second
- Snapshot revision: cbc8a9b1a87023b7fd74e7b3412e6321c0eab003 containing 955717e8.safetensors and htdemucs.yaml
- du -sh confirms 80M at /Volumes/AI/cache/huggingface/hub/models--adefossez--HTDemucs
- scan_cache_dir with HF_HOME=/Volumes/AI/cache/huggingface lists: BAAI/bge-small-en-v1.5 0.13G, Qwen/Qwen3.8-27B 55.59G, adefossez/HTDemucs 0.08G, mlx-community/Qwen3.5-4B-MLX-4bit 3.06G, mlx-community/Qwen3.5-9B-4bit 5.98G
- Command used set -e and a 300s timeout; exit_code 0

## Concepts
- Hugging Face cache
- HF_HOME
- rsync model copy
- scan_cache_dir
- HTDemucs audio separation model
- shared model storage

## Files
- `~/.cache/huggingface/hub/models--adefossez--HTDemucs`
- `/Volumes/AI/cache/huggingface/hub/models--adefossez--HTDemucs/snapshots/cbc8a9b1a87023b7fd74e7b3412e6321c0eab003/955717e8.safetensors`
- `/Volumes/AI/cache/huggingface/hub/models--adefossez--HTDemucs/snapshots/cbc8a9b1a87023b7fd74e7b3412e6321c0eab003/htdemucs.yaml`

_Importance: 5 · Confidence: 1_
