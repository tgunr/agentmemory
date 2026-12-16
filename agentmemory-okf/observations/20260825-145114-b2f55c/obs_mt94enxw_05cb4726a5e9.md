---
type: CommandRun
title: Check HuggingFace cache and local safetensors presence
description: Investigating storage and model availability
resource: agentmemory://observation/obs_mt94enxw_05cb4726a5e9
tags: ["HuggingFace cache", "safetensors", "model weights verification", "bash error handling", "commandrun"]
timestamp: 2026-08-25T20:31:36.111906+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 2
confidence: 1
---
# Summary

The user attempted to audit local model weights and cache directories to verify availability of Qwen models. The command failed due to a syntax or formatting error in the shell script, specifically involving a failed directory change command.

## Facts
- Command attempted to list Qwen2.5 and Qwen3 model directories in ~/.cache/huggingface/hub
- Command attempted to check safetensors files in /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/ and /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Command failed with bash error: 'line 3: cd: %s: No such file or directory'

## Concepts
- HuggingFace cache
- safetensors
- model weights verification
- bash error handling

## Files
- `/tmp/dinfo.txt`

_Importance: 2 · Confidence: 1_
