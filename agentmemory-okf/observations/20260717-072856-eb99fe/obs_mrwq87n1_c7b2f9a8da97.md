---
type: FileRead
title: Read mcp-ollama-router core router.py
description: Post-tool observation of semantic router implementation
resource: agentmemory://observation/obs_mrwq87n1_c7b2f9a8da97
tags: ["semantic routing", "Ollama model router", "embedding-based route selection", "YAML configuration fallback", "fileread"]
timestamp: 2026-07-22T23:41:43.969933+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 4
confidence: 1
---
# Summary

Read the router.py module from the mcp-ollama-router project. The file defines an embedded default YAML config with three semantic routes (coding, math, general) and model assignments with VRAM requirements, plus functions to load config, build a HuggingFace embedding-based semantic router, and route prompts via LLM. This is the core routing logic of the Ollama model router.

## Facts
- File path: /Volumes/AI/Servers/MCP/mcp-ollama-router/src/ollama_router/router.py
- DEFAULT_CONFIG embeds YAML with ollama host (http://localhost:11434), timeout 300s, memory safety_margin_gb 2.0
- Router config uses method "embedding" and llm_model "qwen2.5:1.5b"
- Three routes defined: coding (qwen2.5-coder:7b, deepseek-coder:6.7b), math (qwen2.5-math:7b), general (llama3.2:3b, phi3:mini) with min_vram_gb thresholds
- load_config() reads ~/.ollama-router/config.yaml or falls back to DEFAULT_CONFIG
- build_embedding_router() uses HuggingFaceEncoder "BAAI/bge-small-en-v1.5" and SemanticRouter with local sync
- route_with_llm() uses a fast LLM to determine routing (truncated in output)

## Concepts
- semantic routing
- Ollama model router
- embedding-based route selection
- YAML configuration fallback

## Files
- `/Volumes/AI/Servers/MCP/mcp-ollama-router/src/ollama_router/router.py`

_Importance: 4 · Confidence: 1_
