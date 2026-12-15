---
type: Error
title: Code execution failed due to missing Modal credentials
description: Attempted to fetch Qwen3-14B and Qwen2.5-Coder-14B configurations from Hugging Face
resource: agentmemory://observation/obs_mt7b1g80_0e09d8e11fdc
tags: ["Modal backend", "Hugging Face config.json", "RoPE scaling", "max_position_embeddings", "error"]
timestamp: 2026-08-24T14:01:44.539822+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 3
confidence: 0.9
---
# Summary

The agent attempted to run a Python script to inspect model architectures and RoPE scaling for Qwen models. The execution failed because the underlying execution environment (Modal) lacks the necessary authentication to run the task.

## Facts
- The script intended to fetch config.json files for "Qwen/Qwen3-14B" and "Qwen/Qwen2.5-Coder-14B" via urllib.
- Tool execution failed with a ValueError: Modal backend selected but no direct Modal credentials/config was found.

## Concepts
- Modal backend
- Hugging Face config.json
- RoPE scaling
- max_position_embeddings

_Importance: 3 · Confidence: 0.9_
