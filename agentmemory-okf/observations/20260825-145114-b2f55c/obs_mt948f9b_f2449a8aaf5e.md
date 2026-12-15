---
type: CommandRun
title: Cleanup HuggingFace model cache
description: Removing large model weights to free up disk space
resource: agentmemory://observation/obs_mt948f9b_f2449a8aaf5e
tags: ["HuggingFace cache management", "disk space cleanup", "model weights", "commandrun"]
timestamp: 2026-08-25T20:26:44.924708+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The user executed a command to remove several large HuggingFace model directories from the local cache. This was likely done to manage disk space, although the remaining disk usage remains high at 95%.

## Facts
- Deleted Qwen2.5-14B-Instruct cache
- Deleted Qwen2.5-Coder-14B cache
- Deleted OpenPipe-Qwen3-14B-Instruct cache
- Disk usage after cleanup: 95% (97Gi available on /System/Volumes/Data)

## Concepts
- HuggingFace cache management
- disk space cleanup
- model weights

## Files
- `~/.cache/huggingface/hub/models--Qwen--Qwen2.5-14B-Instruct`
- `~/.cache/huggingface/hub/models--Qwen--Qwen2.5-Coder-14B`
- `~/.cache/huggingface/hub/models--OpenPipe--Qwen3-14B-Instruct`

_Importance: 3 · Confidence: 1_
