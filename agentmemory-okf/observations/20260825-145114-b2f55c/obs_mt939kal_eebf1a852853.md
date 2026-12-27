---
type: CommandRun
title: Disk and model cache inventory check
description: Inspected free space, HF cache, and existing Qwen models
resource: agentmemory://observation/obs_mt939kal_eebf1a852853
tags: ["disk usage", "huggingface cache", "model inventory", "Qwen", "commandrun"]
timestamp: 2026-08-25T19:59:38.489345+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Checked available storage and inventoried cached models to plan a Qwen3 download. The system is nearly full at 95% usage with only 99Gi free, and five Qwen/BGE models already occupy the HF cache. The broad filesystem search timed out before completing, so Ollama model availability remains unconfirmed.

## Facts
- Disk /System/Volumes/Data: 1.8Ti total, 1.7Ti used, 99Gi available, 95% capacity
- HuggingFace cache holds models--BAAI--bge-small-en-v1.5
- HuggingFace cache holds models--mlx-community--Qwen3.5-4B-MLX-4bit
- HuggingFace cache holds models--mlx-community--Qwen3.5-9B-4bit
- HuggingFace cache holds models--OpenPipe--Qwen3-14B-Instruct
- HuggingFace cache holds models--Qwen--Qwen2.5-14B-Instruct
- Recursive find for *qwen3* directories timed out after 180s (exit 124); ollama model dirs not reported

## Concepts
- disk usage
- huggingface cache
- model inventory
- Qwen

_Importance: 4 · Confidence: 1_
