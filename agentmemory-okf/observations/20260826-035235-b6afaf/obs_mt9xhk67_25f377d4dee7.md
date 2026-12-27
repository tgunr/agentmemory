---
type: FileRead
title: Read Hermes develop config.yaml models section
description: Lines 11-22 of /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt9xhk67_25f377d4dee7
tags: ["configuration file", "model list", "Hermes profile", "MLX quantization", "fileread"]
timestamp: 2026-08-26T10:05:40.061117+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The agent read a truncated slice of the Hermes develop profile configuration, specifically the models section listing available AI model identifiers. This reveals the system's model roster, including MLX-quantized variants and general-purpose LLMs, and indicates the file is much larger than the displayed excerpt.

## Facts
- Read lines 11-22 of /Users/davec/.hermes/profiles/develop/config.yaml (offset=11, limit=12)
- File contains a models: list with entries including north-mini-code-1.0:mlx-nvfp4, gemma4:12b-mlx, mistral:latest, llava:latest, viraatdas/Falcon3-7B-Instruct-1.58bit:latest, gemma3:270m, qwen2.5-coder:3b, codestral:latest, qwen2.5-coder:1.5b, qwen2.5:7b, qwen2.5-coder:latest
- File has 1039 total lines, 25598 bytes, is not binary, is not an image; output was truncated with hint to continue at offset=23

## Concepts
- configuration file
- model list
- Hermes profile
- MLX quantization

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
