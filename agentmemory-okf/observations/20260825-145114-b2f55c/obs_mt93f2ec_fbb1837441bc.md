---
type: CommandRun
title: Listed Hugging Face cache model directories; local filesystem search timed out
description: Inspected installed model caches and attempted to locate local Qwen3-8B directories
resource: agentmemory://observation/obs_mt93f2ec_fbb1837441bc
tags: ["Hugging Face model cache", "local model inventory", "command timeout", "commandrun"]
timestamp: 2026-08-25T20:03:55.231605+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The command successfully listed cached Hugging Face model directories, showing several Qwen and embedding models already available locally. The attempted filesystem search for a Qwen3-8B base model did not return results before the command exceeded its 180-second timeout, and the planned disk usage checks did not run to completion.

## Facts
- Hugging Face cache contains models--BAAI--bge-small-en-v1.5
- Hugging Face cache contains models--mlx-community--Qwen3.5-4B-MLX-4bit
- Hugging Face cache contains models--mlx-community--Qwen3.5-9B-4bit
- Hugging Face cache contains models--OpenPipe--Qwen3-14B-Instruct
- Hugging Face cache contains models--Qwen--Qwen2.5-14B-Instruct
- Hugging Face cache contains models--Qwen--Qwen2.5-Coder-14B
- Hugging Face cache contains models--Qwen--Qwen3-14B
- Hugging Face cache contains models--Qwen--Qwen3.8-27B
- The find search for directories named Qwen3-8B* under /Users/davec and /Volumes/AI produced no visible results before timeout
- The command timed out after 180 seconds with exit code 124, so subsequent disk usage checks did not complete

## Concepts
- Hugging Face model cache
- local model inventory
- command timeout

## Files
- `/Users/davec/.cache/huggingface/hub`

_Importance: 3 · Confidence: 1_
