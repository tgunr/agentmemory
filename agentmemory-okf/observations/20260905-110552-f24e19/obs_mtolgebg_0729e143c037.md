---
type: CommandRun
title: Scan Hugging Face cache directory
description: Audit local model repository sizes and integrity
resource: agentmemory://observation/obs_mtolgebg_0729e143c037
tags: ["Hugging Face cache", "model repository audit", "huggingface_hub", "commandrun"]
timestamp: 2026-09-05T16:25:23.022792+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

Ran a Python script via terminal to scan the Hugging Face cache directory. This provides a summary of model sizes, revision counts, and file integrity for locally cached models.

## Facts
- Cache directory located at /Volumes/AI/cache/huggingface
- BAAI/bge-small-en-v1.5 is 0.1G
- Qwen/Qwen3.8-27B is 55.6G
- mlx-community/Qwen3.5-4B-MLX-4bit is 3.1G
- mlx-community/Qwen3.5-9B-4bit is 6.0G
- All scanned repositories report files_ok=True

## Concepts
- Hugging Face cache
- model repository audit
- huggingface_hub

## Files
- `/Volumes/AI/cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
