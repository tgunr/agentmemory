---
type: discovery
title: Inspect LLM environment variables and compression logs
description: Checking configuration for agent memory and LLM providers
resource: agentmemory://observation/obs_muyg5kax_4baac654cf52
tags: ["LLM environment configuration", "AgentMemory auto-compression", "Graph extraction", "Local LLM inference", "Embedding dimensions", "discovery"]
timestamp: 2026-10-07T18:34:23.622821+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 4
confidence: 1
---
# Summary

The user inspected the environment configuration to verify LLM and AgentMemory settings. The system is configured to use a local LLM provider and has automated compression, graph extraction, and consolidation enabled.

## Facts
- OPENAI_BASE_URL is set to a local endpoint (http://127.0.0.1...)
- OPENAI_MODEL is llama3.2:3b
- OPENAI_EMBEDDING_MODEL is qwen3-embedding
- OPENAI_EMBEDDING_DIMENSIONS is 4096
- AGENTMEMORY_AUTO_COMPRESS and AGENTMEMORY_INJECT_CONTEXT are enabled (true)
- GRAPH_EXTRACTION_ENABLED and CONSOLIDATION_ENABLED are enabled (true)
- Recent logs show recurring catalog.updated and integration.updated events

## Concepts
- LLM environment configuration
- AgentMemory auto-compression
- Graph extraction
- Local LLM inference
- Embedding dimensions

## Files
- `~/.agentmemory/.env`
- `/tmp/agentmemory-bridge.log`

_Importance: 4 · Confidence: 1_
