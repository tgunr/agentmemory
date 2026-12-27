---
type: CommandRun
title: Check HuggingFace auth and network access
description: Debugging HF download failures for turboquant-mlx
resource: agentmemory://observation/obs_mt93b6lm_39fd0cf2ec28
tags: ["HuggingFace authentication", "HF token", "network access", "commandrun"]
timestamp: 2026-08-25T20:00:54.053839+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Checked HuggingFace authentication state and connectivity. No HF token is configured anywhere (env or cache file), and even an unauthenticated request to a public model config returns 401, suggesting network/auth gating. The installed huggingface_hub version uses a different CLI module path than expected.

## Facts
- No HF_* or HUGGING* environment variables set
- No token file present at ~/.cache/huggingface/token
- huggingface_hub.commands.huggingface_cli module not found (different CLI entrypoint in installed version)
- curl to public model file https://huggingface.co/Qwen/Qwen3-8B-Instruct/resolve/main/config.json returned HTTP 401

## Concepts
- HuggingFace authentication
- HF token
- network access

## Files
- `~/.cache/huggingface/token`

_Importance: 5 · Confidence: 1_
