---
type: Search
title: Qwen3-14B YaRN Context Scaling Research
description: Investigating how to extend Qwen3-14B context to 128K using YaRN
resource: agentmemory://observation/obs_mt7b1bij_0545ea35db10
tags: ["YaRN rope_scaling", "context window extension", "max_position_embeddings", "Rotary Positional Embeddings (RoPE)", "search"]
timestamp: 2026-08-24T14:01:38.440302+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 5
confidence: 1
---
# Summary

The search results clarify the discrepancy between the default 32K/40K embeddings and the potential 128K context window. It identifies the specific YaRN configuration parameters required to scale the rotary embeddings for Qwen3 models.

## Facts
- Qwen3-14B's base max_position_embeddings is 32,768.
- The config.json often shows 40,960 (32,768 for reasoning/output + 8,192 for prompt).
- To achieve 128K context, a YaRN rope_scaling factor of 4.0 is used: {"rope_type": "yarn", "factor": 4.0, "original_max_position_embeddings": 32768}.
- vLLM documentation suggests setting --max-model-len 131072 to enable the full extended context.

## Concepts
- YaRN rope_scaling
- context window extension
- max_position_embeddings
- Rotary Positional Embeddings (RoPE)

_Importance: 5 · Confidence: 1_
