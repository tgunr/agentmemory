---
type: Search
title: Searched ollama config.yaml for Qwen3 and turboquant model references
description: post_tool_call hook captured search_files result
resource: agentmemory://observation/obs_mt9w7d2p_3fc5dc61a4a9
tags: ["configuration search", "YAML config", "ML model configuration", "turboquant", "search"]
timestamp: 2026-08-26T09:29:44.687148+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A search was run against the Ollama profile configuration to locate all references to Qwen3 models and turboquant settings. The results show the config defines default models, a turboquant section with multiple model entries, and several model configuration blocks pointing to local MLX model files.

## Facts
- Searched /Users/davec/.hermes/profiles/ollama/config.yaml with pattern qwen3-14b-tq4|Qwen3.8-27B-tq4-g64|turboquant:|model:.*qwen3
- Found 9 matches across 9 lines in the config file
- Matches include model paths such as /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Config references multiple Qwen3 variants: qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, qwen3-8b-tq4
- turboquant section appears at line 58 with default_model and nested model entries at lines 64 and 66

## Concepts
- configuration search
- YAML config
- ML model configuration
- turboquant

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
