---
type: CommandRun
title: Verify HuggingFace cache and TQ4 artifacts
description: Checking for orphan model directories and safetensors existence
resource: agentmemory://observation/obs_mt94b4si_5b36c28b95b7
tags: ["HuggingFace cache management", "TQ4 quantization", "safetensors", "MLX quantization", "commandrun"]
timestamp: 2026-08-25T20:28:51.327056+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

The user attempted to run a complex shell script to audit HuggingFace model caches and verify the presence of TQ4 quantization artifacts. The command failed due to a formatting error in the shell script (likely a malformed printf or cd command inside the string).

## Facts
- Command attempted to verify deletion of Qwen2.5-14B and Qwen3-14B models in ~/.cache/huggingface/hub/
- Command attempted to list safetensors in /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/ and /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/
- The command execution failed with a bash error: cd: %s: No such file or directory

## Concepts
- HuggingFace cache management
- TQ4 quantization
- safetensors
- MLX quantization

## Files
- `~/.cache/huggingface/hub/models--Qwen--Qwen2.5-14B-Instruct`
- `~/.cache/huggingface/hub/models--Qwen--Qwen2.5-Coder-14B`
- `~/.cache/huggingface/hub/models--OpenPipe--Qwen3-14B-Instruct`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64/`

_Importance: 3 · Confidence: 1_
