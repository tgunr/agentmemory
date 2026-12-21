---
type: Search
title: Grep found Ollama and DeepSeek config in ~/.hermes/config.yaml
description: Searched Hermes config for ollama, 11434, deepseek, and local model references
resource: agentmemory://observation/obs_mwzg7d46_45ad1b45455c
tags: ["Ollama local model configuration", "DeepSeek model routing", "YAML config grep search", "search"]
timestamp: 2026-11-27T20:42:58.470871+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 4
confidence: 1
---
# Summary

A terminal grep searched ~/.hermes/config.yaml for Ollama, DeepSeek, port 11434, and local model references. The output reveals a local Ollama router configuration pointing to localhost:11434, multiple DeepSeek model definitions (including deepseek-r1 and deepseek-coder-v2 variants), and provider mappings. This establishes how the system routes between local Ollama models and cloud providers.

## Facts
- Command: grep -n -i "ollama\|11434\|deepseek\|local.*model" ~/.hermes/config.yaml | head -30
- ollama-router section at line 585 with server at line 588
- OLLAMA_HOST: http://localhost:11434 at line 592
- PYTHONPATH: /Users/davec/MCP_Local/mcp-ollama-router/src at line 593
- deepseek/deepseek-v4-pro model at line 686
- deepseek-provider at line 848, ollama-cloud-provider at line 869
- Multiple model entries lines 936-967 including deepseek-r1 variants and deepseek-coder-v2
- DeepSeek-R1-Distill-Qwen-14B-Uncensored at line 1014 with name: Ollama at line 1015
- Line 1112 describes unloading TQ model from RAM and restoring cloud model

## Concepts
- Ollama local model configuration
- DeepSeek model routing
- YAML config grep search

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
