---
type: Search
title: Search for ollama_num_ctx usage
description: Grepping codebase for context window configuration
resource: agentmemory://observation/obs_mvw8ejoy_ba17dbf771a1
tags: ["context window", "Ollama configuration", "model provider pattern", "VRAM management", "search"]
timestamp: 2026-10-31T10:01:35.788789+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

The user searched for all occurrences of "ollama_num_ctx" to understand how the Ollama context window size is managed within the Hermes agent. The search revealed implementation details in model providers, agent initialization, and conversation loops.

## Facts
- ollama_num_ctx is used to configure the local context window in Ollama.
- It is mapped to extra_body["options"]["num_ctx"] in custom model providers.
- The value can be overridden in config.yaml via model.ollama_num_ctx.
- The agent attempts to detect the context window via query_ollama_num_ctx if no override is provided.

## Concepts
- context window
- Ollama configuration
- model provider pattern
- VRAM management

## Files
- `./plugins/model-providers/custom/__init__.py`
- `./.kilo/worktrees/foil-mailman/agent/conversation_loop.py`
- `./.kilo/worktrees/foil-mailman/agent/agent_init.py`

_Importance: 5 · Confidence: 1_
