---
type: FileRead
title: Read agentmemory src/config.ts provider and opt-in section
description: Lines 150-215 of /opt/mcp/agentmemory/src/config.ts
resource: agentmemory://observation/obs_mxucng44_b488c214c979
tags: ["LLM provider configuration", "environment variables", "premium model cost warning", "opt-in hints", "fileread"]
timestamp: 2026-12-19T11:44:21.844897+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

This read inspected agentmemory's configuration logic for LLM providers, API key mapping, premium model cost warnings, and opt-in hints. It confirms provider selection is environment-driven and separate embedding providers are supported. The displayed range stops before the embedding opt-in implementation.

## Facts
- Includes a premium-model cost warning naming cheaper alternatives and AGENTMEMORY_SUPPRESS_COST_WARNING.
- LLM_PROVIDER_NAMES are anthropic, openai, gemini, openrouter, and minimax.
- LLM_PROVIDER_KEYS maps each provider to required environment variables.
- REMOTE_EMBEDDING_PROVIDER_KEYS includes gemini, openai, voyage, cohere, and openrouter.
- llmOptInHint validates selected provider and keys, or reports found keys when no provider is selected.
- The snippet ends at the start of embeddingOptInHint.

## Concepts
- LLM provider configuration
- environment variables
- premium model cost warning
- opt-in hints

## Files
- `/opt/mcp/agentmemory/src/config.ts`

_Importance: 3 · Confidence: 1_
