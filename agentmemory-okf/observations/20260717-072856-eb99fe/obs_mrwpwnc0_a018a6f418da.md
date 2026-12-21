---
type: FileRead
title: Read README for Ollama Model Router MCP Server
description: Documentation covers features, installation, config, MCP client integration, and workflow patterns
resource: agentmemory://observation/obs_mrwpwnc0_a018a6f418da
tags: ["MCP server", "Ollama", "semantic routing", "embedding-based classification", "VRAM-aware model selection", "YAML configuration", "local LLM model routing", "fileread"]
timestamp: 2026-07-22T23:32:44.444665+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 4
confidence: 1
---
# Summary

Read the README for the mcp-ollama-router project, documenting an MCP server that semantically routes prompts to local Ollama models while checking available VRAM/RAM. It details dual tools (get_recommended_ollama_model and route_and_generate), config at ~/.ollama-router/config.yaml, MCP client registration, and three integration workflows including custom route definitions with min_vram_gb model constraints.

## Facts
- Project is an MCP server that routes prompts to the best-suited local Ollama model based on prompt domain and currently available memory (VRAM/RAM)
- Key features: memory-aware model selection (checks available VRAM and system RAM, factoring in currently loaded models), semantic routing via fast embedding-based classification, and YAML-configurable model registry and routing utterances
- Installation: cd ollama-model-router-mcp then pip install -e .
- Configuration file location: ~/.ollama-router/config.yaml, with example in config.example.yaml
- MCP client config example registers server named "ollama-router" with command "python", args ["-m", "ollama_router.server"], env OLLAMA_HOST=http://localhost:11434; applies to ~/.config/kilo/kilo.jsonc or ~/.mcp.json
- Two available tools: get_recommended_ollama_model (returns best model, detected route, estimated memory impact) and route_and_generate (selects model and returns generated response directly)
- Workflow pattern 1: one-shot autonomous generation using route_and_generate for quick summarization, simple code, or math
- Workflow pattern 2 (recommended for complex tasks): two-step agent planning — call get_recommended_ollama_model first, verify VRAM feasibility, then execute via Ollama /api/generate or /api/chat endpoint, avoiding silent router failures on large prompts
- Workflow pattern 3: customization by adding routes under routes: in config.yaml with utterances and models list (each having name, min_vram_gb, description); example adds a "security" route with deepseek-coder:33b (18.0 GB) and qwen2.5-coder:7b (5.0 GB)
- Custom route changes require restarting the MCP server or client to reload configuration
- README is 83 lines, 3504 bytes

## Concepts
- MCP server
- Ollama
- semantic routing
- embedding-based classification
- VRAM-aware model selection
- YAML configuration
- local LLM model routing

## Files
- `/Volumes/AI/Servers/MCP/mcp-ollama-router/README.md`

_Importance: 4 · Confidence: 1_
