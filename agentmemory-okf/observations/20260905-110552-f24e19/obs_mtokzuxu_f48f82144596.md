---
type: CommandRun
title: Check HuggingFace cache size and AI volume disk space
description: Terminal command run to inspect local model cache and remote SMB volume
resource: agentmemory://observation/obs_mtokzuxu_f48f82144596
tags: ["HuggingFace model cache", "SMB network mount", "disk space monitoring", "MLX quantized models", "commandrun"]
timestamp: 2026-09-05T16:12:31.429054+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

Ran terminal command to check local HuggingFace cache size and remote AI volume capacity. The local cache is 8.7G containing four model families including MLX-quantized Qwen models, while the SMB-mounted /Volumes/ai has 627Gi free of 1.2Ti. This informs storage decisions for large model files.

## Facts
- ~/.cache/huggingface cache size: 8.7G
- Cached models: HTDemucs, BAAI/bge-small-en-v1.5, mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit
- /Volumes/ai is SMB mount (smbfs) from //davec@SAMBA/ai
- /Volumes/ai capacity: 1.2Ti total, 627Gi available, 48% used

## Concepts
- HuggingFace model cache
- SMB network mount
- disk space monitoring
- MLX quantized models

## Files
- `/Users/davec/.cache/huggingface`
- `/Volumes/ai`

_Importance: 4 · Confidence: 1_
